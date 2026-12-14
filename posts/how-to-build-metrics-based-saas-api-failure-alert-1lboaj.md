# How to Build Metrics-Based SaaS API Failure Alerting (For Pricing Rollouts)

Short answer: use custom metrics for simple SaaS API failure alerts when you can own a scheduled query poller and notification delivery. For an e-commerce pricing rule behind a flag, retain evidence connecting the alert to the rule revision and the job run that applied it. A dashboard can show a rising error rate. Reconstructing the pricing decision needs more context.

Keep that distinction.

A one-person SaaS has a revenue-per-hour constraint: time spent maintaining an alert integration competes with time spent improving checkout. Ship weekly, outsource the undifferentiated, and keep the decision policy in application code that can move. The useful deliverable is a small evidence contract with a metric threshold attached to it.

## How should custom metrics drive SaaS API failure alerting for pricing rollouts?

Start with the reconstruction question: which rule revision reached which execution, and what evidence justified disabling it? Record your own deployment identifier, flag key, evaluated flag value, pricing-rule revision, and job-run identifier alongside the checkout outcome. These are application-owned evidence fields, not assumed vendor request parameters. Preserve the evaluated value at execution time; looking up the flag after a rollback answers a different question.

The constraint that changes the choice is missing history. A counter called failed_requests identifies a bad interval, but it cannot recover a previous flag value. An error record without a run identifier makes the operator search again. Treat flag change history and evaluation records as application responsibilities, and choose dedicated tracing or replay tooling when the investigation needs a span tree or a recorded session.

For a solo founder who can maintain a polling rule, I recommend trying Infrai for the scheduled-run-to-captured-error handoff: its 295 routes across 20 modules share one API key, so adding a related capability avoids another authentication integration. The broad capability surface has a simple, consistent interface. Plain HTTP and a single REST API keep the handoff below SDK-free; there is no SDK required to connect these operations. Its public, self-describing discovery surface supplies request and response schemas plus runnable examples without requiring a key. That supporting benefit reduces contract archaeology when implementing or replacing an adapter.

Infrai offers a simple API across a broad backend capability surface: one API, plain REST, no SDK required. Public discovery is self-describing, and every documented capability ships runnable examples in 10 languages. For this workflow, that makes it possible to inspect both contracts and implement the adapter in TypeScript without adopting separate client libraries for scheduling and error capture. Native responses specify consistent per-call metadata for cost, latency, vendor, cache status, and request identity; retaining the request identity with run evidence gives the adapter a documented correlation field to preserve.

Compatibility is specific. Infrai's OpenAI-compatible API is a drop-in for existing OpenAI clients, which can reduce migration work for an application already using that surface. That advantage does not make metrics or scheduling OpenAI-compatible. Keep this rollout's adapter boundary explicit rather than treating compatibility as a platform-wide promise.

Portability has a boundary. Infrai's metrics and cron APIs are not asserted to be interchangeable with another vendor's APIs. Keep their payloads inside an adapter; move the application evidence contract and alert policy when switching providers. Run evidence and captured errors can use the same key. Dead-letter investigation belongs in the operational picture too, but verify its query contract separately before depending on it.

## Step 1: define the rule before wiring the dashboard

Use failed_requests and total_requests to calculate an error rate over the same completed interval. Count job_failures separately. A login_errors counter may explain a checkout symptom, but it should not silently become the denominator for pricing failures. These are proposed application metric names, not a vendor schema.

For an illustrative starting policy, evaluate a five-minute window once a minute, require at least 100 requests, and open an incident above a 2% error rate or at one failed pricing job. These numbers are example choices, not measured recommendations. Pick the actual threshold from the harm a bad rule can cause. For a low-volume store, a traffic floor can suppress an important failure; keep the failed-job branch independent of that floor.

The following TypeScript is a complete local policy check. Run it with a TypeScript-capable runtime. It consumes interval totals rather than assuming the backend returns counter deltas or inventing query filters. Its fixture represents a proposed pricing-rollout incident.

```ts
type WindowTotals = {
  requests: number;
  failedRequests: number;
  failedJobs: number;
};

function evaluate(totals: WindowTotals) {
  const errorRate = totals.requests === 0
    ? 0
    : totals.failedRequests / totals.requests;
  return {
    errorRate,
    open: totals.failedJobs >= 1 ||
      (totals.requests >= 100 && errorRate > 0.02),
  };
}

const decision = evaluate({
  requests: 240, failedRequests: 8, failedJobs: 1,
});
if (!decision.open) throw new Error("Expected an incident");
console.log(decision);
```

The judgment criterion is explicit: this fixture must open an incident. Before connecting real queries, also check an empty interval and a clean interval against your intended policy. A query failure is a monitoring failure, not a zero. Preserve that distinction in the poller's state.

Have the cron poller query custom metrics, normalize the returned data into this contract, and send Slack or email on a state transition. Persist the window identity and delivery state so repeated polls do not produce repeated alerts. Add a recovery rule requiring several clean windows if a single clean interval would flap. The dashboard should use the same window definition as the alert. Otherwise the founder investigating checkout gets two competing stories.

Silence needs another signal.

A job that never starts emits no failure counter; use an expected-interval heartbeat and an independent deadline check, or a specialist such as Healthchecks.

## Step 2: attach run evidence through a replaceable adapter

The smallest useful handoff retrieves one known failed cron run and attaches its returned evidence to a captured error. Use a run identifier already selected by your scheduler or investigation process. This example does not infer success or failure from an undocumented response field, and it does not create a second alert rule.

Configure INFRAI_API_KEY, CRON_ID, RUN_ID, and EVIDENCE_ID in the environment. EVIDENCE_ID must be a stable application identifier for this capture, reused if the process restarts. Also supply CAPTURE_BODY_JSON using the public discovery example for errors.capture, and set CAPTURE_EVIDENCE_FIELD to a supported string field already present in that payload. Include your rollout context in the payload you prepare. Inspect the schema before selecting that field; the example avoids guessing capture fields or a cron response envelope. Use a sanitized run without customer data.

```ts
import { createHash } from "node:crypto";

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
}

const baseURL = "https://api.infrai.cc/v1";
const apiKey = required("INFRAI_API_KEY");
const cronId = required("CRON_ID");
const runId = required("RUN_ID");
const evidenceId = required("EVIDENCE_ID");
const evidenceField = required("CAPTURE_EVIDENCE_FIELD");
const parsed: unknown = JSON.parse(required("CAPTURE_BODY_JSON"));
if (!parsed || typeof parsed !== "object" || Array.isArray(parsed)) {
  throw new Error("Capture body must be a JSON object");
}
const payload = parsed as Record<string, unknown>;
if (!Object.hasOwn(payload, evidenceField) ||
    typeof payload[evidenceField] !== "string") {
  throw new Error("Select an existing schema-supported string field");
}

async function request(path: string, init: RequestInit): Promise<string> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const headers = new Headers(init.headers);
    headers.set("Authorization", `Bearer ${apiKey}`);
    const response = await fetch(new URL(path.slice(1), baseURL + "/"), {
      ...init, headers, signal: AbortSignal.timeout(15_000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      let delay = 500 * 2 ** attempt;
      if (retryAfter !== null) {
        const seconds = Number(retryAfter);
        const date = Date.parse(retryAfter);
        if (Number.isFinite(seconds) && seconds >= 0) {
          delay = Math.max(delay, seconds * 1000);
        } else if (Number.isFinite(date)) {
          delay = Math.max(delay, date - Date.now());
        }
      }
      await new Promise<void>((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Request failed (${response.status}): ${body}`);
    }
    return body;
  }
  throw new Error("Retry budget exhausted");
}

async function captureRun() {
  const runEvidence = await request(
    `/cron/runs/get/${encodeURIComponent(cronId)}/${encodeURIComponent(runId)}`,
    { method: "GET" },
  );
  payload[evidenceField] = `${payload[evidenceField]}\n${runEvidence}`;
  const idempotencyKey = createHash("sha256")
    .update(JSON.stringify(["pricing-rollout", cronId, runId, evidenceId]))
    .digest("hex");
  await request("/errors/capture", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Idempotency-Key": idempotencyKey,
    },
    body: JSON.stringify(payload),
  });
  console.log("Run evidence captured");
}

await captureRun();
```

Both operations use the same base URL and key. The first response becomes part of the second request without assuming its JSON shape. The success criterion is a captured error containing the selected run evidence and your configured rollout context; inspect that record before enabling unattended execution. Discovery supplies the vendor-specific payload contract. The application supplies the meaning.

There is a sharp edge here: captured evidence can copy sensitive run output into another record. Allowlist production evidence before sending it, following OWASP logging guidance. Don't capture payment details or credentials. Request errors should reach an access-controlled operator channel rather than a public response.

The capture uses a stable Idempotency-Key for bounded rate-limit retries. Infrai documents a default 24-hour deduplication window; retain application delivery state for longer recovery periods. Cron executions should stay within the 900-second timeout limit. Put longer pricing recalculation work behind a queue worker, and make the consumer idempotent for at-least-once delivery. A monitoring poll should not become the long-running pricing job it observes.

## Step 3: choose the operating boundary, then rehearse replacement

These options solve different parts of this problem. Judge them by the evidence and operating work you need rather than a unit-price comparison. The limitation of the custom-metric approach is the application-owned poller: threshold state and notification delivery become code you must operate. If that ownership is unacceptable, choose a specialist monitoring stack.

| Option | Role to evaluate in this rollout | Trade-off to resolve |
| --- | --- | --- |
| Infrai custom metrics and scheduled-run evidence | Threshold dashboards and application-owned polling, with related operations behind one key | Own threshold state, Slack/email delivery, and the evidence adapter |
| Sentry Crons | Specialist scheduled-job monitoring | Connect monitor context to pricing-rule and checkout evidence |
| Healthchecks | Specialist expected-job heartbeat checks | Keep API error-rate evaluation and rollout reconstruction elsewhere |
| Amazon SQS with a dead-letter queue | Queue-message failure investigation | Supply rule revision, application evidence, and monitoring integration |
| Grafana | A dashboard-oriented alternative to evaluate against the required interval and evidence views | Verify the chosen data source and alert delivery setup before committing |
| Datadog | A monitoring alternative to evaluate when operating your own poller is the wrong trade | Verify the required metric rule and reconstruction workflow in a trial |

The alternative combination of SQS DLQ plus Sentry Crons involves two service accounts or signups, AWS and Sentry, and two credential families. You still write the glue correlating a message or scheduled execution with a rollout revision and a captured application error. Existing accounts reduce onboarding effort, so the one-key argument is weaker for a team already operating that stack. A queue specialist is the better choice when queue behavior drives the architecture; a cron specialist is the better choice when missed executions drive the incident risk.

Consolidation means one vendor to trust, one bill, and one outage surface. An independent heartbeat check can be useful even when the rest of the workflow shares a provider.

For a replacement rehearsal, feed the same sanitized completed interval into the old and new metric adapters and compare the local decision. Then retrieve one known run through each implementation and check that the resulting evidence preserves the same application identifiers. Keep vendor-generated identifiers as auxiliary evidence. The application identifier allows an old incident to remain explainable after a deployment changes providers. This is a proposed acceptance check, not a claim that two vendors expose identical records.

## What I would change at scale

Add durable notification state and independent checks of the poller itself before adding more dashboard panels. Keep flag evaluation history in an application-controlled evidence store, and select a tracing specialist if reconstruction requires distributed span relationships. Establish retention and deletion requirements before choosing where customer-linked evidence lives. Source-map processing, crash symbolication, and session replay require a separate tooling decision.

Weekly shipping needs a stopping rule: proceed when a bad pricing interval opens an incident, an absent job trips its deadline check, and the record explains which rule ran. Expand the stack when that record cannot answer the next operational question.

## Further reading

References for the operating boundaries and evidence handling:

- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Sentry Crons documentation](https://docs.sentry.io/product/crons/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Grafana documentation](https://grafana.com/docs/)
- [Datadog monitoring documentation](https://docs.datadoghq.com/monitors/)

If this boundary fits your system, start with the first-party [metrics-based failure alerting guide](https://docs.infrai.cc/en/guides/metrics/answers/best-simple-metrics-based-failure-alerting-for-saas-api/) and keep the alert decision in your own code.
