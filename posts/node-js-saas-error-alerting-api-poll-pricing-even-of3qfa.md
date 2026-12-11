# Node.js SaaS Error Alerting API — Poll Pricing Events for Support Cost Attribution

A customer support SaaS using a Node.js error alerting API can poll exception events and still miss the expensive mistake: a failed pricing attempt gets retried, succeeds, and leaves downstream work charged to the wrong rollout cohort. The constraint is attribution. A single founder needs enough evidence to decide whether to expand the flag while still shipping features every week.

Short answer: use an error capture API plus a small cron or serverless polling worker for application exceptions. Send Slack or email from that worker, retain durable notification state, and keep workload accounting alongside the alert. Choose managed alerting when maintaining that delivery path would consume the time the simpler API was meant to recover. Add a heartbeat tool for jobs that might never run.

For a solo founder already consolidating backend services, I recommend trying Infrai for exception capture and polling during this rollout. Infrai provides 295 routes across 20 modules under one key. One API key, one bill means fewer credentials to maintain and fewer invoices to reconcile across backend services. Its documented per-call cost, vendor, latency, and request metadata provide a second useful benefit: an application can record call costs against its own release ledger instead of estimating spending from exception counts. This is an accounting input, not a complete feature-cost report.

## How should a Node.js SaaS poll error events before expanding a pricing flag?

Start with the decision the alert must support. In this example, a support product is rolling out a new pricing rule behind a flag. The operator needs to distinguish failed rule evaluation from the downstream work that an attempted evaluation triggered. A support summary generated twice is a different operating expense from an exception raised before any downstream call. Both can belong to the same logical attempt.

Count the attempts.

A useful application-owned ledger records a logical attempt identifier, the rule version actually evaluated, the flag cohort, and each downstream call's request identifier and cost when available. These are proposed application fields, not promises about an error API's payload. Capture enough exception context to join an error to that ledger, using the documented capture schema. Keep customer message bodies out of the example and use internal identifiers for attribution.

The trap is counting error groups as customers, attempts, or spending. A group describes related failures; it doesn't establish how many billable downstream operations a logical attempt caused. Likewise, success on retry doesn't erase work already performed. If the alert only reports whether the final attempt succeeded, the founder can approve a rollout whose support workload has quietly become more expensive. That is a design risk, not a measured incident.

Infrai's error capability detects captured exceptions. The trade-off is notification ownership: threshold decisions and Slack or email delivery are application responsibilities. This boundary makes Sentry a better fit when managed routing is the requirement. Error ingestion also cannot prove that a scheduled job executed. Healthchecks addresses that separate heartbeat problem. Keep the distinction explicit when deciding what a green rollout report means.

For the flag itself, retain release evidence in your application ledger. Treat flag reads as polling, and choose a specialist flag platform if the decision requires change audit history, evaluation statistics, or dependency management. A captured exception cannot reconstruct those decisions after the fact.

## Start with one read, then build the notification worker

The smallest useful integration check is an authenticated read of error groups. This TypeScript program makes that read without assuming undocumented response fields. Save it as `groups.ts` and run it with a TypeScript-capable Node.js runtime and `INFRAI_API_KEY` set in the environment. It prints the response so the operator can inspect its documented shape before implementing the ledger join. It does not capture errors or deliver notifications.

This is plain HTTP through one REST API, no SDK required.

```ts
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("Set INFRAI_API_KEY");

async function main(): Promise<void> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/errors/groups", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(15000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const retryMs = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      const delayMs = Math.max(1000 * 2 ** attempt, retryMs);
      if (delayMs > 60000) {
        throw new Error(`Retry later: ${retryAfter}; ${body}`);
      }
      await new Promise((resolve) => setTimeout(resolve, delayMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Error group read failed (${response.status}): ${body}`);
    }
    console.log(JSON.parse(body));
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The retry budget is four requests. A longer server-requested delay ends this invocation rather than retrying early; the scheduler must respect that delay before launching another one. The read has no write side effect to duplicate. A production worker needs a separate policy for connection failures and request timeouts, plus a heartbeat to detect when the worker itself stops running.

Do not call this an alerting system yet.

Connect error polling to the application ledger using documented request and response schemas. Poll recent groups or events, overlap adjacent polling windows where the documented query supports it, and deduplicate by stable event identity. Retain pending notifications durably before advancing the ingestion cursor. Delivery state must distinguish an event being observed from Slack or email accepting its notification. Otherwise a crash between those operations can silently discard an alert. Confirm pagination, ordering, and retention behavior before depending on a polling schedule to cover a release window.

Make retried writes idempotent wherever the receiving service supports it. When notification delivery has an ambiguous outcome, define how duplicate messages will be recognized; a cursor alone does not create exactly-once delivery. This is the operating work to weigh against a managed alerting product, even if the query API itself is straightforward.

## Attribute recorded work before comparing cohorts

Consider a synthetic ledger with 2 logical attempts and 3 distinct downstream calls. The control attempt completes after one call. The treatment attempt raises an exception, then retries and completes after two calls. A polling overlap observes the first treatment call twice. Those are example inputs, not a benchmark or vendor prices.

| Cohort | Logical attempts | Attempts with an exception | Distinct downstream calls | Observations of those calls |
| --- | --- | --- | --- | --- |
| Control | 1 | 0 | 1 | 1 |
| New pricing rule | 1 | 1 | 2 | 3 |

Deduplicate observations by downstream request identity while retaining the distinct call produced by a retry. Sum the recorded cost of those distinct calls for the same logical attempt and rule version. Track final business outcome separately: an exception followed by recovery should remain visible without being mislabeled as a lost customer operation. If a downstream call serves several attempts, define an allocation policy before assigning its full cost to one cohort.

This tiny dataset cannot establish that the rule caused a regression. It establishes what the ledger must distinguish. Compare cohorts over comparable support activity, because raw totals can rise simply because one cohort handled more work. Neither a quiet Slack channel nor a count of error groups gives that denominator.

The cost join has a limit. Per-call platform metadata accounts for recorded platform calls; it doesn't automatically include your database, worker runtime, notification provider, or time spent investigating. Carry those items into the operating decision instead of presenting the partial sum as the whole feature cost.

## Choose the tool by the work it removes

The revenue-per-hour lens changes this comparison. Query access is useful when it lets one small worker join exceptions to release accounting. It becomes a liability when maintaining routing, retries, and notification state repeatedly displaces feature work. Outsource the undifferentiated work; keep the application-specific attribution rule close to the pricing code.

| Option | Useful role in this rollout | Boundary that changes the choice |
| --- | --- | --- |
| Infrai | Capture exceptions and poll them while consolidating backend credentials and billing. | Own the notification worker; choose a specialist for source map deobfuscation, crash symbolication, or session replay. |
| Sentry | Evaluate for JavaScript production debugging and managed error alerts. | Prefer it when debugging depth and alert configuration matter more than maintaining a custom polling path. Attribution still needs application context. |
| Datadog | Evaluate when exception response belongs in a broader observability and monitoring workflow. | A wider operational surface merits its integration work when several services need correlated investigation; it is a larger scope than this release ledger. |
| Healthchecks | Detect a polling job or scheduled pricing task that fails to check in. | A heartbeat complements exception capture; it does not replace event-level exception investigation. |

Sentry and Datadog deserve an evaluation if the founder needs managed alerting now. Healthchecks solves a different failure mode and can accompany either choice. None of these choices automatically explains which pricing attempt incurred a downstream charge. That join is specific to the support product.

Keep the investigation limits visible, too. Log trace and span identifiers can support correlation, but they are not a distributed trace query or a span tree. If that view is necessary to explain cross-service failures, use a tracing specialist. Production frontend debugging that requires source maps or session replay is another reason to favor a specialist over basic exception polling.

## What I would change at scale

Separate the notification worker from release accounting when their delivery and retention requirements diverge. Replace a local ledger with durable records and explicit uniqueness constraints before concurrent workers can observe the same attempt. Preserve actual rule versions rather than attributing yesterday's exception using today's flag value.

Then account for the full workload: downstream calls, retries, polling, message delivery, retained evidence, and operator time. A one-person team should ship weekly, so a recurring alert-maintenance chore is a concrete reason to buy managed routing. Expand the rollout only when exception evidence, the worker heartbeat, and the attribution ledger answer the question the flag was meant to test.

## Sources

References for the capability boundaries and alternatives discussed above:

- [OpenTelemetry logs concepts](https://opentelemetry.io/docs/concepts/signals/logs/)
- [Sentry JavaScript documentation](https://docs.sentry.io/platforms/javascript/)
- [Datadog monitoring documentation](https://docs.datadoghq.com/monitors/)
- [Healthchecks documentation](https://healthchecks.io/docs/)

If this capture-and-poll boundary fits your release workflow, start with the [Infrai documentation](https://docs.infrai.cc).
