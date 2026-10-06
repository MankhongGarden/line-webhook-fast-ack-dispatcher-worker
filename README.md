# Surviving LINE's 5-Second Webhook Timeout When Your Bot Imports Anthropic SDK, Sharp, and googleapis
## The Fast-Ack Pattern, Plus a Dispatcher/Worker Split for When `after()` Alone Isn't Enough

**TL;DR**
- LINE's Messaging API gives your webhook **5 seconds** to return 200 or it retries. With heavy deps (`@anthropic-ai/sdk` + `sharp` + `googleapis` + Supabase client), cold-start lambda init alone burned 3-5 seconds — `after()` never even ran.
- Symptom: LINE Developers Console "Verify" shows "A timeout occurred"; the first message after any idle period silently vanishes; sporadic lone 401s in logs that are actually LINE retries, not signature failures.
- The fix is **two routes**, not one: a *light dispatcher* (LINE SDK + crypto only, cold start ~1s) that acks LINE in <100ms via `after()`, plus an internal *worker* on a separate path where all the heavy SDKs live. ~50 lines split across two files.
- Bonus: when production traffic increased, three more idempotency gotchas surfaced — LINE retries, manual user resends, and a sequence-number race when N images arrive in one webhook payload. A four-layer dedupe ends up being the right answer.
- Verified on Next.js 16 + Vercel Fluid Compute over 3 weeks of production LINE OA traffic in Thailand.

---

## Why this turned into a thing

I shipped a LINE bot that reads images, runs them through Claude vision, and replies with a structured summary in a LINE group. First week of production traffic exposed three failure modes the public LINE bot tutorials don't cover:

1. **`maxDuration = 60` and `after()` looked sufficient.** They aren't. On a cold lambda the *module init* phase pulled in `@anthropic-ai/sdk` (~1.2s) + `sharp` (~0.8s native binding) + `googleapis` (~1.5s — Drive upload for image archiving) + `@supabase/supabase-js` (~0.4s). That's 3-5s of cold-start before my `POST(req)` handler started running. LINE's 5-second timer was already on its way out.

2. **A single 401 in logs is not what you think.** Public tutorials say "401 = signature secret mismatch." On a cold start, it's usually LINE *retrying* a request whose cold-start exceeded 5s. The retry gets to your warm lambda, succeeds, but logs show one orphaned 401 from the earlier-but-now-discarded attempt. I spent 90 minutes hunting a non-existent secret-mismatch bug before realizing.

3. **Idempotency on `line_message_id` alone isn't enough.** LINE retries → different webhook deliveries with the *same* message_id, fine. But: a user forwards an image (fresh message_id, same content) → looks like new work. A user sends 3 images at once → 3 events arrive in one webhook payload → my `nextSequence(round_id)` (a `SELECT count + 1`) race-conditioned and gave them all the same primary key → 2 of 3 saved as "บันทึกไม่สำเร็จ".

The patterns below fix all three. They're stacked, not interchangeable.

---

## The architecture in one picture

```
LINE Platform
    │  POST /api/line/webhook  (x-line-signature)
    ▼
┌────────────────────────────────────────────┐
│ Dispatcher (LIGHT bundle · cold ~1s)        │
│  ── verify HMAC SHA-256 signature           │
│  ── after() → fetch internal worker         │
│  ── return 200 OK to LINE in <100ms         │
└──────────────┬──────────────────────────┘
               │ POST /api/line/process (x-internal-secret)
               ▼
┌────────────────────────────────────────────┐
│ Worker (HEAVY bundle · cold 3-5s OK)        │
│  ── 4-layer idempotency check               │
│  ── Anthropic vision / Sharp / Drive / DB   │
│  ── replyMessage with quoteToken            │
│  ── auto-fallback to pushMessage on expiry  │
└─────────────────────────────────────────────┘
```

LINE sees only the dispatcher. The dispatcher's cold start budget is tiny because nothing heavy is even imported transitively. The worker's cold start eats into the `replyToken` window (~60s for message events), not the webhook ack window.

---

## Phase 1 — Fast-ack with `after()` (the single-route version)

This is the well-documented pattern. Most public LINE tutorials stop here. It's right *if* your handler is light.

```ts
// src/app/api/line/webhook/route.ts — single-route version
import { NextRequest, after } from "next/server";
import { webhook } from "@line/bot-sdk";
import crypto from "node:crypto";

export const runtime = "nodejs";
export const maxDuration = 60;

function verifyLineSignature(body: string, signature: string): boolean {
  const secret = process.env.LINE_CHANNEL_SECRET;
  if (!secret || !signature) return false;
  const hash = crypto.createHmac("sha256", secret).update(body).digest("base64");
  // Equal-length buffers required by timingSafeEqual; both sides are 44-char base64.
  return crypto.timingSafeEqual(Buffer.from(hash), Buffer.from(signature));
}

export async function POST(req: NextRequest): Promise<Response> {
  const signature = req.headers.get("x-line-signature") ?? "";
  const body = await req.text(); // RAW body — JSON.parse would lose byte fidelity, breaking HMAC
  if (!verifyLineSignature(body, signature)) {
    return new Response("invalid signature", { status: 401 });
  }
  const payload = JSON.parse(body) as { events: webhook.Event[] };

  // Return 200 NOW, process events AFTER response is sent.
  after(async () => {
    await Promise.allSettled(
      payload.events.map((e) =>
        handleEvent(e).catch((err) => console.error("[webhook] event failed", e, err)),
      ),
    );
  });

  return Response.json({ ok: true });
}
```

Four non-negotiable details:

- **`after()`, not floating Promise.** On Vercel, when the lambda's response is sent, the instance is terminated. A fire-and-forget Promise gets killed mid-Claude-call. `after()` keeps the instance alive until the callback finishes, up to `maxDuration`.
- **Raw body, not `req.json()`.** HMAC signs the exact bytes LINE sent. Re-serializing the parsed JSON reorders keys or changes whitespace → hash mismatch → 401 on every legit request.
- **`Promise.allSettled`, not `Promise.all`.** If event 1 fails (Claude rate limit, network blip), events 2-N still need to process. `Promise.all` short-circuits.
- **`timingSafeEqual`, not `===`.** Constant-time comparison prevents timing-based signature guessing. Both buffers must be equal length (LINE's signature is always 44-char base64).

**`maxDuration` sizing:** size to your worst-case handler time, not your average. `60` is fine for text-only or single Claude calls. **For vision pipelines, multi-pass refinement, or any chain that runs >2 Claude calls per event, bump to `180-300`.** I hit 60s timeouts with a vision pass1 + per-line refine pass2 on long images — reply never sent, user waited 4 minutes for nothing. Vercel's current ceiling is 300s; pick the smallest value that comfortably exceeds your p99 handler time.

---

## Phase 2 — When `after()` alone isn't enough

`after()` only helps *once you've reached `POST(req)`*. If module-level imports take 3-5s to evaluate on a cold lambda, LINE's 5s timer fires before your handler runs at all.

### Diagnostic ladder

Don't jump to "secret mismatch" on a lone 401 — it's ambiguous between genuine signature failure and LINE retrying a cold-start timeout. Walk this order:

1. **Click "Verify" in LINE Developers Console → Messaging API → Webhook URL.** If it says "A timeout occurred," you have a cold-start problem, not a secret problem. Verify uses a known-good signature; if it times out, the bundle is too heavy to reach `POST` in 5s.

2. **Measure cold response time directly:**
   ```bash
   curl -sS -o /dev/null -w "%{time_total}s\n" \
     -X POST \
     -H "x-line-signature: $(node -e 'process.stdout.write(require(\"crypto\").createHash(\"sha256\").update(\"x\").digest(\"base64\"))')" \
     -H "content-type: application/json" \
     -d '{}' \
     https://your-app/api/line/webhook
   ```
   Cold response > 2s = bundle is too heavy. (The signature here is bogus and will return 401, but the response time tells you how long cold-start + handler-reach took.)

3. **Only after eliminating cold-start should you suspect secret mismatch.** A true secret error shows in Verify specifically as 401, not timeout.

### Symptoms in production

- LINE Verify intermittently shows "A timeout occurred" — most often on freshly-deployed channels or after quiet stretches
- Sporadic single 401s in Vercel logs at the *exact moment* a user says the bot "didn't reply" — these are LINE retries of a timed-out cold-start
- Bot replies fine when actively used, then ghosts after ~10-15 minutes idle (cold lambda)

---

## Phase 3 — The dispatcher/worker split

Keep the dispatcher's bundle to just `@line/bot-sdk` + `node:crypto`. Put everything heavy in a separate worker route, invoked via internal HTTPS.

### The light dispatcher

```ts
// src/app/api/line/webhook/route.ts — LIGHT, cold start ~1s
import { NextRequest, after } from "next/server";
import { webhook } from "@line/bot-sdk";
import { verifyLineSignature } from "@/lib/line"; // only imports @line/bot-sdk + crypto

export const runtime = "nodejs";
export const maxDuration = 30;

export async function POST(req: NextRequest): Promise<Response> {
  const signature = req.headers.get("x-line-signature") ?? "";
  const body = await req.text();
  if (!verifyLineSignature(body, signature)) {
    return new Response("invalid signature", { status: 401 });
  }
  const payload = JSON.parse(body) as { events: webhook.Event[] };
  const baseUrl = process.env.NEXT_PUBLIC_APP_URL ?? "";
  const workerSecret = process.env.INTERNAL_WORKER_SECRET ?? "";

  after(async () => {
    await Promise.allSettled(
      payload.events.map((event) =>
        fetch(`${baseUrl}/api/line/process`, {
          method: "POST",
          headers: {
            "content-type": "application/json",
            "x-internal-secret": workerSecret,
          },
          body: JSON.stringify({ event }),
        }).catch((err) => console.error("[webhook] dispatch failed", err)),
      ),
    );
  });

  return Response.json({ ok: true });
}
```

### The heavy worker

```ts
// src/app/api/line/process/route.ts — HEAVY, cold start 3-5s OK
import { NextRequest } from "next/server";
import { webhook } from "@line/bot-sdk";
import { handleEvent } from "@/lib/line/process"; // pipeline · Anthropic · sharp · googleapis

export const runtime = "nodejs";
export const maxDuration = 300;

export async function POST(req: NextRequest): Promise<Response> {
  if (req.headers.get("x-internal-secret") !== process.env.INTERNAL_WORKER_SECRET) {
    return new Response("forbidden", { status: 403 });
  }
  const { event } = (await req.json()) as { event: webhook.Event };
  await handleEvent(event);
  return Response.json({ ok: true });
}
```

### Why this works

- **Dispatcher bundle no longer pulls heavy SDKs transitively** → cold start drops from ~3-5s to ~1s, well clear of LINE's 5s window.
- **Worker cold start (still 3-5s) happens *after* the 200 has gone to LINE.** It eats into the `replyToken` window (~60s for message events), not the webhook ack window.
- **`INTERNAL_WORKER_SECRET`** (any random 64-char hex) prevents outsiders from posting fake events to the worker; the dispatcher remains the only public entry point. Even though the worker URL is guessable, the secret gate keeps it secure-by-deny-default.

### Sizing the `replyToken` budget

LINE's message-event `replyToken` is valid for ~60 seconds. Worker cold start (~3-5s) + your AI pipeline (~5-30s) must fit inside that. If your pipeline exceeds ~50s, fall back to `pushMessage` instead of `replyMessage` — `pushMessage` has no token expiry but counts against your monthly free-tier quota. A `sendReplyWithFallback()` wrapper that tries `replyMessage` first and degrades to `pushMessage` on `Invalid reply token` (HTTP 400) is the right abstraction:

```ts
async function sendReplyWithFallback(
  replyToken: string,
  to: string,
  messages: webhook.Message[],
) {
  try {
    await client.replyMessage({ replyToken, messages });
  } catch (e: any) {
    if (e?.statusCode === 400 && /Invalid reply token/i.test(e.message)) {
      // Token expired — push instead, preserve quoteToken if you used one
      await client.pushMessage({ to, messages });
      return;
    }
    throw e;
  }
}
```

### When NOT to split

If your webhook only does small/sync work (text parsing → DB write → text reply, no AI/image/Drive), the single-route `after()` pattern is fine. Splitting adds an internal HTTP hop you don't need. The split's value scales with bundle weight.

---

## Bonus — Four-layer idempotency taxonomy

Once the cold-start problem is solved, traffic exposed three more failure modes that single-key idempotency doesn't catch. Layer them:

### Layer 1 — LINE retries (network blips)

LINE retries the same event when your webhook is slow. They retry with the same `message.id`. Use it as a primary idempotency key:

```ts
// Before doing any expensive work
const { data: existing } = await sb
  .from("jobs")
  .select("id, code")
  .eq("line_message_id", args.messageId)
  .maybeSingle();
if (existing) {
  // Already processed — skip Claude call, just re-reply the same result
  await replyToken(existing);
  return;
}
```

### Layer 2 — UNIQUE constraint as backstop

The app-level check has a TOCTOU window (two retries arrive within milliseconds, both see "not yet processed", both call Claude). Backstop with a DB constraint:

```sql
alter table jobs
  add constraint jobs_line_message_id_unique unique (line_message_id);
```

On INSERT collision, Postgres returns `23505`. Treat it as "another instance won the race; fetch theirs and reply."

### Layer 3 — Content-hash dedupe for manual resends

LINE retries share a message_id. **Manual user resends do not.** When a user forwards an image, long-presses → resend, or sends from a second device, each gets a fresh `message_id`. Layer 1+2 don't catch any of this.

Dedupe on the SHA-256 of the image content within a scope (per-day · per-group · per-round — whatever your business logic defines as "the same submission"):

```ts
const sha256 = crypto.createHash("sha256").update(imageBytes).digest("hex");
const scopeKey = `${groupId}:${todayUtc}`;
const hashFlag = `content_hash:${sha256}`;

const { data: prior } = await sb
  .from("jobs")
  .select("id, code")
  .eq("scope_key", scopeKey)
  .contains("warning_flags", [hashFlag])
  .limit(1)
  .maybeSingle();

if (prior) {
  // User resent same image — reply with the existing job's code
  await replyText(replyToken, `image already submitted as ${prior.code}`);
  return;
}

// Otherwise, proceed and tag the new job with the hash
await sb.from("jobs").insert({
  // ...
  warning_flags: [hashFlag],
});
```

Storing the hash in an array column avoids a schema migration. Trade-off: no index → fine up to ~100k rows. Past that, add a dedicated `content_hash text` column with a B-tree index.

### Layer 4 — Sequence race when N events land in parallel

When the user sends **3 images in one batch**, LINE delivers them as 3 events in the same webhook payload. `Promise.allSettled` dispatches them all in parallel, and a `nextSequence(roundId)` helper (typical `SELECT count(*) + 1` then INSERT) is NOT atomic. All 3 reads return the same count; all 3 INSERTs try the same code; one wins, the other two get `23505` on the `jobs.code` UNIQUE constraint and the user sees "บันทึกไม่สำเร็จ" replies for them.

Fix: retry the INSERT with `seq + 1` until a free slot opens.

> **Correction (2026-10):** don't compute the starting `seq` with `count(*)` per round, as the original version of this guide did. If your code column is unique **globally**, a renamed round or a shared date prefix makes every retry collide, and the loop gives up. Derive it from `max(code)` with the same prefix instead. The full incident and fixed `nextSequence` are in [docs/production-incidents.md](docs/production-incidents.md#1-a-retry-loop-that-hid-a-collision-the-layer-4-bug).

```ts
async function insertJobWithSeqRetry(
  round: Round,
  lineMessageId: string | null,
  buildRow: (code: string) => Record<string, unknown>,
  maxAttempts = 15,
): Promise<{ code: string; data: Record<string, unknown> & { id: string }; alreadyExisted: boolean }> {
  let seq = await nextSequence(round.id);
  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    const code = makeJobCode(round, seq);
    const { data, error } = await sb.from("jobs").insert(buildRow(code)).select("*").maybeSingle();
    if (!error && data) return { code, data, alreadyExisted: false };

    if (error?.code === "23505") {
      // If the conflict is on line_message_id, a peer just inserted for THIS message — return theirs
      if (lineMessageId && /line_message_id/i.test(error.message ?? "")) {
        const { data: existing } = await sb
          .from("jobs")
          .select("*")
          .eq("line_message_id", lineMessageId)
          .maybeSingle();
        if (existing) return { code: existing.code, data: existing, alreadyExisted: true };
      }
      // Otherwise it's a code collision — increment seq and retry
      seq++;
      continue;
    }
    throw error;
  }
  throw new Error("exhausted seq retries");
}
```

**Side benefit:** defer expensive side effects (Drive upload, external API calls) until *after* the DB insert succeeds. Previously, when the race caused N-1 retries, each retry had already uploaded to Drive — creating N orphan files per real submission. The pattern is: reserve code via DB insert (with `image_url: null`) → upload Drive using the now-stable code → `UPDATE jobs SET image_url`.

### Layer summary

| Layer | Catches | Defense |
|---|---|---|
| 1. app check on `line_message_id` | LINE network retries | Read-before-write |
| 2. UNIQUE constraint on `line_message_id` | TOCTOU race between retries | DB-level backstop |
| 3. content hash within scope | manual user resends (different `message_id`, same bytes) | Compute SHA-256, query before INSERT |
| 4. seq retry-on-conflict | N images in one webhook payload racing for the same primary code | Loop with `seq++` until a slot opens |

If you only build Layer 1, you'll see retry-duplicate work. If you build 1+2, you stop network retries but pay 3-16× when a user resends manually. If you build 1+2+3, you cover individual events but break on a 3-image batch. All four together is what production-grade looks like.

---

## Other gotchas worth knowing

- **Channel "Allow bot to join group chats" defaults to OFF.** Without flipping it, LINE auto-removes the bot from any group within ~1 second of being added. The webhook logs show `POST /api/line/webhook 200` for the join event — meaning your code ran fine, LINE itself rejected the join. Spent 15 minutes debugging code before checking the toggle.
- **Auto-reply messages must be disabled** in BOTH LINE Developers Console *and* LINE Official Account Manager. They're separate engines that both run by default and produce race conditions with your webhook replies.
- **Channels start in "Developing" status.** Your own LINE account works; second test accounts get `400 bad request: this channel is now developing status. user needs to have developer role`. Click Publish (top-right badge), fill the required metadata (privacy URL + terms URL — placeholders returning 200 are fine for channel publish).
- **Setting webhook URL via API beats pasting into the dashboard.** Survives env changes (preview → production domain) and is scriptable. Use `PUT /v2/bot/channel/webhook/endpoint` with `{ endpoint }`. There's also a `POST .../test` endpoint that sends a signed empty-events payload — if it returns `success: false, statusCode: 401`, your `LINE_CHANNEL_SECRET` env var is missing or wrong.
- **PowerShell `"value" | vercel env add NAME prod --force` silently saves an empty string.** I had `channelSecret = ""` in prod for an hour. Pull env back down with `vercel env pull` and check length. Use the Node-spawn workaround for CLI multi-line input.

---

## Cost reality

The dispatcher/worker split costs nothing in dollars — both routes run on Vercel's same plan, and the internal HTTPS hop adds ~50ms to your AI pipeline (negligible vs. a 5-30s Claude vision call).

What it *saves* is cost from duplicate runs. Before fast-ack + idempotency, my bot was processing each user message 9-16 times (LINE retries × parallel events × manual resends). At ~$0.02 per Claude vision call, that's 9-16× spend on every user submission. Fixing it dropped the per-message processing cost back to 1×, plus eliminated the user-visible "บันทึกไม่สำเร็จ" failures.

For deferred-AI architectures (decoupling the AI call from the webhook and running it in a Claude Code routine on a flat-rate Max plan instead of pay-per-call API), the monthly AI cost can drop to within the Max plan's quota. But that's a separate pattern with its own trade-offs (users wait hours instead of seconds for the AI-enriched reply) and not covered here.

---

## Anti-patterns to skip

- **Floating Promise instead of `after()`.** On Vercel, the lambda dies when the response is sent. Your Claude call gets killed mid-stream.
- **Parsed body for HMAC verification.** Re-serializing the JSON reorders keys → hash mismatch → 401 on every legit request. Always use the raw `req.text()`.
- **Single-key idempotency only.** Catches LINE retries; misses manual resends and parallel-event races. The four-layer approach is what production needs.
- **Treating a lone 401 as "secret mismatch."** Usually it's LINE retrying a cold-start timeout. Walk the diagnostic ladder before regenerating secrets.
- **Setting `maxDuration = 60` "just to be safe."** If your worst case is 90s, the lambda kills the reply silently and the user sees nothing. Size to p99 + headroom.
- **Skipping the worker secret because "no one knows the URL."** Anyone who reads your dispatcher source (or guesses) can post fake events. The shared secret is one line; add it.

---

## Lessons

1. **The webhook timeout is a *system* contract, not a function contract.** Your handler can be perfect; if module init takes 5s on cold-start, you've already lost. Treat the dispatcher's bundle weight as a hard constraint.
2. **A 401 in logs is signal, not diagnosis.** On LINE bots specifically, it's likelier to mean "cold-start timeout" than "wrong secret." Verify in the console first; rotate secrets last.
3. **Idempotency is a property of your *use case*, not a single column.** LINE retries are network-shaped (same id, same bytes). User resends are intent-shaped (different id, same bytes). Parallel events are scheduler-shaped (different id, different bytes, same primary key target). Each needs its own layer.
4. **The split-route pattern composes.** Once you have a worker behind an internal secret, all sorts of async patterns become easy — scheduled retries, batch processing, queued backfill. The dispatcher just stays small and fast.
5. **`replyToken` expiry is a load-bearing detail.** If your pipeline crosses ~50s, your `replyMessage` call returns 400 and the user gets nothing. `sendReplyWithFallback()` that auto-degrades to `pushMessage` is a one-time wrapper that turns slow-pipeline outages into successful (slightly slower) replies.

---

## Disclaimer

- This pattern is verified on Next.js 16 + Vercel Fluid Compute as of May 2026. Vercel's cold-start behavior, bundle resolution, and `after()` semantics may evolve.
- The 4-layer idempotency assumes a Postgres-shaped database (Supabase). The pattern transfers to other stores (DynamoDB conditional writes; Mongo unique indexes) but the exact code shapes will differ.
- `replyToken` validity is documented by LINE as "limited time" without a specific number; I've observed ~60s in practice. Test your own pipeline's p99 before depending on the fallback wrapper.
- The worker secret pattern (`INTERNAL_WORKER_SECRET`) is defense-in-depth, not authentication. Don't expose your worker URL in client code — keep it server-side only.

---

*If you've built LINE bots that hit cold-start timeouts in different bundle shapes — or found dedupe layers I'm missing — I'd be curious to compare notes. Especially around what your `replyToken` p99 looks like in production.*

---

## Reference implementation

```bash
npx create-line-bot my-bot
```

[**create-line-bot**](https://github.com/MankhongGarden/create-line-bot) scaffolds a LINE bot on Next.js 16 + Supabase + Vercel with the fast-ack dispatcher/worker split and all four idempotency layers already wired.

---

## More in this series

- [Five ways a production LINE bot failed quietly, and what caught each one](docs/production-incidents.md)
