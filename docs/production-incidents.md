# Five Ways a Production LINE Bot Failed Quietly — and What Caught Each One

**TL;DR**
- These are real incidents from one LINE bot in production in Thailand (May 2026). The bot reads photos users send to a LINE group, runs them through Claude vision, and records the result to a database and a Google Sheet. It uses the dispatcher/worker split from the [main guide](../README.md).
- None of the five showed up as "the bot is down" on a dashboard. Users noticed first, every time.
- One of them is a bug in the code this repo published earlier (Layer 4, `nextSequence`). The corrected version is below and in the main README.
- The common thread: **a failure is only visible if something records it.** Most of these failed before the first row was written, behind a retry loop, or behind a friendly error message.

---

## 1. A retry loop that hid a collision (the Layer 4 bug)

**What users saw:** every new photo got "couldn't save" for an entire day's batch.

**What the logs said:** `insertJobWithSeqRetry: exhausted 15 attempts`.

**Cause:** job codes look like `L-260515-001`. They're made from a date prefix plus a sequence number, and `jobs.code` has a **global** UNIQUE constraint. The sequence came from counting rows **per round**:

```ts
// WRONG — counts within one round, but the UNIQUE constraint is global
async function nextSequence(roundId: string) {
  const { count } = await sb.from("jobs")
    .select("*", { count: "exact", head: true })
    .eq("round_id", roundId);
  return (count ?? 0) + 1;
}
```

An admin renamed a round's date (15th to 14th). The old jobs kept their `L-260515-*` codes. When a new round for the 15th opened, its count started at 0, so it tried `-001`, `-002`, … up to `-015`. Every one already existed, and the retry loop ran out.

The retry loop from the main guide worked as designed. It retried 15 times and then threw one generic error, which hid the real problem: the counter and the constraint disagreed about what "unique" meant.

**Fix:** derive the next number from the same thing the constraint protects, which is the highest existing code with that prefix:

```ts
async function nextSequence(round: Round): Promise<number> {
  const prefix = makeJobCode(round, 0).replace(/\d+$/, ""); // "L-260515-"
  const { data } = await sb.from("jobs")
    .select("code")
    .like("code", `${prefix}%`)
    .order("code", { ascending: false })
    .limit(1)
    .maybeSingle();
  if (!data) return 1;
  const n = parseInt(data.code.slice(prefix.length), 10);
  return Number.isFinite(n) ? n + 1 : 1;
}
```

Two caveats:
- Ordering by `code` is a **text** sort. It only works if the number is zero-padded to a fixed width (`001`, not `1`). At `1000` with three-digit padding, `"1000" < "999"`, and the bug comes back.
- The retry loop still matters for the parallel-events race. It's a backstop, not the allocator.

**Rule:** compute the next key from the scope of the unique constraint, not from a scope that seems to mean the same thing. And when a retry loop gives up, log what it collided with.

---

## 2. Failures that left no trace in the database

**What users saw:** "couldn't save the image" on every message, including plain text commands.

**What the database showed:** nothing. No failed rows. Earlier that evening, five photos had saved normally. Then there was silence.

**Cause:** the Google OAuth refresh token behind the Sheets and Drive writes had expired (`invalid_grant`). The access token cached from earlier that day kept working until it expired. After that, every request failed at the first Google call, and that call ran **before** the job row was inserted. The failure handler wrote a "failed job" row, but only for failures that happened after the insert.

So the evidence looked like "nothing happened", not "everything failed".

**Fixes:**
- Re-authorized and moved the OAuth app out of "Testing" so tokens stop expiring every 7 days. That root cause is [a separate writeup](https://github.com/MankhongGarden/google-oauth-nonexpiring-refresh-token).
- Detection: a listener on the OAuth client logs to a table whenever Google rotates the refresh token, so a change is visible before it breaks.
- Triage rule: **successes earlier, then a gap, while users report failures = suspect something upstream of your first write** (auth, an upload, a third-party API). Don't wait for failed rows. They won't come.

**Rule:** make sure the earliest possible failure point leaves a record, by writing the attempt row first or at least logging and alerting at the edge. An empty table during an incident is a symptom, not reassurance.

---

## 3. The friendly error message that pointed the wrong way

**What users saw:** "Sorry, saving the *image* failed", even when they had sent a text command.

**Cause:** the worker turned exceptions into friendly Thai replies by matching the error **text**:

```ts
if (/timeout|timed out/i.test(msg))   return "System is slow, please resend";
if (/drive|google|sheet/i.test(msg))  return "Drive/Sheet problem, admin will follow up";
if (/supabase|postgres/i.test(msg))   return "Database problem, please resend";
// ...
return "Saving the image failed, please resend";   // default
```

The OAuth failure's message was `invalid_grant`. It contains none of those words, so it fell through to the default, and the default had been written when the bot only handled photos. Users were told their image failed. That sent us looking at the image pipeline first.

**Rule:** classify a failure by **which stage it happened in**, not by the words in the error. Wrap each stage (auth, upload, AI, database, reply) and tag the error there. Keep the default reply neutral ("couldn't process your message"), because the default is the one that runs when you have no idea what happened.

---

## 4. Production quietly ran old code for days

**What users saw:** fixes that had been "shipped" didn't take effect.

**Cause:** a script generated a TypeScript file containing a template literal. Content with an unescaped backtick closed the template early. What was left (`043 = ...`) became an invalid legacy octal in strict mode. Every build failed from then on. The hosting platform kept serving the last successful build, so the site stayed up and nothing paged anyone. Several commits in a row never reached production.

**Fix:** escape backticks in the generator, and typecheck the generated file before committing it (`tsc --noEmit <file>`).

**Rule:** "the site is up" and "the site runs my latest commit" are different checks. After a deploy, confirm the live version. A build stamp or commit hash on a health endpoint makes that a one-line `curl`.

---

## 5. The 401s worth a second look

This one is covered in the [main guide](../README.md#phase-2--when-after-alone-isnt-enough). A single 401 in webhook logs is ambiguous, so confirm with LINE's own **Verify** button before rotating secrets. It's listed here because it was the first theory every time the bot misbehaved, and it was wrong every time.

---

## A detection checklist that would have caught all five sooner

| Check | Catches | How |
|---|---|---|
| Alert when a retry loop gives up | #1 | Log the colliding key, not just "exhausted" |
| Alert on "successes, then silence" during active hours | #2 | Compare recent inbound webhook count with rows written |
| Record the attempt before the first external call | #2 | Insert a pending row first, or log at the edge |
| Stage-tagged errors with a neutral default reply | #3 | Wrap each stage; don't regex the message |
| Live version check after every deploy | #4 | Commit hash on a health endpoint |
| LINE's webhook error statistics and error notification email | delivery failures | [Check webhook error causes and statistics](https://developers.line.biz/en/docs/messaging-api/check-webhook-error-statistics/) · [Error notification](https://developers.line.biz/en/docs/partner-docs/error-notification/) |
| Full error text from your host's logs | all | e.g. `vercel logs <app> --json`, because the table view shortened messages to a few characters in our CLI version |

The second row is the cheapest, highest-value one. If LINE delivered 40 messages in the last hour and you wrote 0 rows, something is wrong, whatever the error logs say.

---

## Tooling

If your bot keeps its work in a queue table, [line-bot-ops-mcp](https://github.com/MankhongGarden/line-bot-ops-mcp) lets Claude or Cursor read queue health, list failed jobs and retry them. [create-line-bot](https://github.com/MankhongGarden/create-line-bot) scaffolds a bot with that queue already in place.

---

*Dates and details are from one bot's incident log, May 2026. Your stack will fail in different places, but the pattern repeats: the failures that hurt are the ones that leave no record.*
