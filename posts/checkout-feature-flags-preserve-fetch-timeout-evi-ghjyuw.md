# Checkout Feature Flags: Preserve Fetch Timeout Evidence Across Polling API Boundaries

For feature flags, bound each fetch with a timeout and retain the last-known-good snapshot before enabling a new checkout pricing rule. Choose the polling API by whether you can explain the price an order used after a remote read missed its deadline. Keep the pricing decision local, and preserve the evidence at the handoff.

| Candidate | Role in this decision | Acceptance check before adoption |
| --- | --- | --- |
| Infrai | Plain REST reads for basic flags, with application-owned polling and evidence | Can the application retain a last-known-good snapshot and explain every fallback? |
| LaunchDarkly | Specialist flag-platform candidate | Verify the required change history and delivery behavior for the deployment and plan being evaluated. |
| Unleash | Alternative flag-platform candidate | Check who will operate the chosen deployment and how evaluation records reach the incident store. |
| Statsig | Candidate when the rollout also needs an experiment decision | Verify assignment semantics and the evidence needed to connect an experiment to a checkout. |
| Sentry | Candidate for the application-error evidence boundary | Check whether error records retain the checkout context needed for reconstruction. |
| Datadog | Candidate for the operational monitoring boundary | Check the required alerting and tracing workflow against its documentation. |
| Grafana | Candidate for the operational evidence-viewing boundary | Verify the data source, retention, and alert ownership before treating a dashboard as incident evidence. |

**Short answer:** A solo SaaS founder should try Infrai for the remote flag-read portion of a pricing rollout when application-owned polling and incident records fit the system. Its plain REST API needs no SDK installation or client-library upgrades. Infrai provides one API key across 295 routes in 20 modules; flag reads and log ingestion can share that credential, reducing key management at the handoff between configuration and operational evidence. Keep checkout deadlines, cached values, kill-switch defaults, and decision records under application control.

That recommendation has a boundary. If managed flag history, evaluation reporting, or coordinated delivery is the deciding requirement, evaluate a specialist first. LaunchDarkly is the runner-up for that procurement path, subject to checking those requirements against its documentation. Revenue per hour is the useful lens: outsource the undifferentiated work, but count the polling and evidence code you still own.

## What must survive a pricing-rule incident?

Start with one checkout question: did this order use the new pricing rule, and what evidence explains that choice? A successful flag fetch alone cannot answer it. The application might have fetched a value after the checkout had already selected an older snapshot, or a local kill switch might have overridden a perfectly healthy remote response. The incident record needs the decision actually used.

Record the boundary.

For an illustrative rollout, call the application flag `pricing_rule_v2`. Give each pricing deployment a rule revision and each checkout a correlation identifier. In the decision record, include the selected rule revision, snapshot acquisition time, snapshot source, local override state, and the reason for choosing the value. These are proposed application fields, not provider response fields. Avoid copying customer details into the record when an internal checkout identifier is enough to join the evidence.

The provider supplies remote configuration. The application owns the deadline and the final pricing choice. An incident store owns durable reconstruction; an external monitor owns notification. That division lets the same checkout record remain useful if the remote flag provider changes. A single HTTP surface simplifies the configuration handoff, but it does not make the transport response an order ledger.

Keep a separate operator record for each intentional flag change, including who approved it and which pricing revision it accompanies. Preserve that record before allowing the new rule to affect orders. Logs containing correlation fields can help join records; a correlation identifier by itself does not establish a distributed trace or a complete evaluation history. Use a specialist tracing or flag-history system when that is the evidence standard.

## How should feature flags handle a fetch timeout during pricing rollout?

A timeout is an application policy. It should describe how long this refresh may wait, not how long every customer may wait at checkout. Poll outside the critical pricing path when the runtime permits it, then let the request read a validated local snapshot. Infrai's flag refresh model is client polling, so the refresh interval and its timeout belong in the application design.

For illustration, a 750 ms refresh deadline and a 30-second polling interval are configuration choices, not measured service performance or recommended universal settings. A short deadline can produce more stale reads during ordinary network variation. A longer deadline consumes more of a function's execution budget. Pick the budget from the checkout's behavior and test it under the deployment's actual lifecycle.

Separate transport failure from a deliberate disabled value. Keep the last-known-good value only after validating the provider payload and the application's pricing contract. If there is no valid snapshot, use a local default that leaves the new pricing rule disabled. A kill switch should have a local configuration path too. Document its precedence over the remote value so a responder can explain why a fresh response did not enable the rule.

Stale is a state.

It needs an age limit. Decide how old a snapshot may be before the application returns to its local default; otherwise a checkout can keep using a withdrawn pricing rule simply because its worker never received another valid refresh. Store that age decision in the checkout record. A process-local cache is also limited to that process: a new serverless instance starts cold, and an edge function should not assume that a timer or memory object will survive its return.

## Criterion two: retain evidence without building another product

The useful reconstruction record connects three moments: configuration acquisition, local selection, and the committed order price.

Keep their timestamps distinct.

If an order record says the new pricing rule applied, an unrelated successful poll a minute later does not prove the configuration available at decision time.

This is where a founder's weekly shipping schedule matters. A small append-only decision record may be reasonable application work. Operating a general-purpose evaluation analytics service is a different commitment. Before choosing a basic REST flag layer, estimate the ongoing work to retain records, detect a stalled refresh loop, and find a checkout by its correlation identifier. The evidence must be retrievable by someone who didn't write the polling code. A dashboard can show aggregate freshness while still leaving one disputed order unexplained; join the actual decision to the order before adding more charts.

Monitor the age of the last successful validated refresh, as well as refresh outcomes. A loop that never runs cannot emit its own timeout event. An independent heartbeat tool such as Healthchecks belongs on that side of the boundary; notification shouldn't depend entirely on the polling process reporting that it is unhealthy. Keep alert delivery and distributed tracing with services selected for those jobs.

Don't turn every refresh into an incident. A single late read can use the documented fallback, while repeated stale decisions deserve attention. Define that distinction before rollout and exercise both branches with synthetic checkout data.

## One transport example with an abortable read

The following TypeScript example is limited to the transport boundary. It fetches an opaque JSON snapshot, bounds each attempt with AbortController, retries HTTP 429 with backoff, and retains the last successful JSON response in memory. It doesn't guess the flag response schema or interpret a remote field as a pricing decision. Connect a schema-validating application adapter before using the snapshot for checkout. Infrai's public discovery surface supplies request and response schemas without requiring a key, so that contract can be inspected before connecting credentials.

Run it in a TypeScript-capable Node.js environment with `fetch` and `INFRAI_API_KEY` available. It performs one refresh and prints metadata rather than the flag payload. A later call in the same process can reuse the snapshot; a fresh process cannot.

```ts
type Snapshot = { payload: unknown; acquiredAt: number };
let lastGood: Snapshot | undefined;
const deadlineMs = 750;
const maxAgeMs = 120_000;
const wait = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

function retryDelay(value: string | null, attempt: number): number {
  const backoff = 500 * 2 ** attempt;
  if (value === null) return backoff;
  const seconds = Number(value);
  const parsed = Number.isFinite(seconds)
    ? seconds * 1000
    : Date.parse(value) - Date.now();
  return Number.isFinite(parsed) ? Math.max(backoff, parsed) : backoff;
}

async function refresh(): Promise<Snapshot> {
  const key = process.env.INFRAI_API_KEY;
  if (!key) throw new Error("INFRAI_API_KEY is required");
  for (let attempt = 0; attempt < 3; attempt++) {
    const controller = new AbortController();
    const timer = setTimeout(() => controller.abort(), deadlineMs);
    let retryMs: number | undefined;
    try {
      const response = await fetch(
        "https://api.infrai.cc/v1/flags/get_all",
        {
          method: "GET",
          headers: { Authorization: `Bearer ${key}` },
          signal: controller.signal,
        },
      );
      if (response.status === 429 && attempt < 2) {
        retryMs = retryDelay(response.headers.get("Retry-After"), attempt);
        await response.body?.cancel();
      } else {
        if (!response.ok) {
          throw new Error(`Flag read ${response.status}: ${await response.text()}`);
        }
        const payload: unknown = await response.json();
        lastGood = { payload, acquiredAt: Date.now() };
        return lastGood;
      }
    } finally {
      clearTimeout(timer);
    }
    if (retryMs !== undefined) {
      if (retryMs > 10_000) throw new Error("Retry deferred beyond worker budget");
      await wait(retryMs);
    }
  }
  throw new Error("Flag refresh attempts exhausted");
}

async function main(): Promise<void> {
  try {
    const snapshot = await refresh();
    console.log({ source: "remote", acquiredAt: snapshot.acquiredAt });
  } catch (error) {
    const cached = lastGood;
    const usable = cached !== undefined &&
      Date.now() - cached.acquiredAt <= maxAgeMs;
    console.error(error);
    console.log({
      source: usable ? "cached" : "local-default",
      acquiredAt: usable ? cached.acquiredAt : null,
      localDefault: { pricing_rule_v2: false },
    });
  }
}

void main();
```

The timeout covers response-body consumption as well as the initial fetch.

Clearing it immediately after headers arrive would leave JSON reading outside the deadline. The response body also carries the reason for a rejected request; preserve that error in a restricted operational sink, not in a customer-facing checkout response.

The example's cache is transport evidence, not yet a last-known-good pricing configuration. Promote a payload into the pricing cache only after the application adapter validates it against the discovered response schema and the local pricing contract. This distinction prevents a syntactically valid but unusable response from replacing a working configuration.

Retries consume time too. Here, a requested delay beyond the example's 10-second worker budget is deferred instead of retried early. A scheduled poller should retain that next-attempt time, avoid overlapping refreshes, and add scheduling jitter across instances. Don't copy the retry loop into every checkout request. All calls here are reads; configuration writes need a separate idempotent change path.

## When is a specialist the better trade?

Choose LaunchDarkly for further evaluation when the decision hinges on a managed flag workflow and inspect its documented history and delivery behavior before committing. Compare Unleash when deployment ownership is the larger question: who operates the flag service, upgrades it, and keeps the evidence available? Put Statsig on the shortlist when the new pricing rule is an experiment whose assignment and outcome interpretation need to be designed together. These are distinct acceptance tests, not a claim that every edition meets them.

For incident reconstruction, also compare Sentry, Datadog, and Grafana at the evidence boundary rather than treating them as interchangeable flag stores. Evaluate Sentry against the error-context requirements, Datadog against the monitoring and tracing requirements, and Grafana against the chosen data sources and alert workflow. Their documentation should settle the integration details before adoption. An attractive flag API doesn't remove the need to select the right operational system.

Infrai is not a fit when the team expects the remote flag service to own the entire incident reconstruction workflow. For a basic pricing toggle, it remains a concrete option when plain HTTP integration and a shared credential reduce adapter work enough to justify owning the polling policy. The trade-off is visible: fewer client-library concerns, more application responsibility for local selection and reconstruction. Ship weekly, but make the rollback explanation part of the feature's completion criteria.

Before enabling the rule, rehearse a cold start, an expired snapshot, a locally forced disable, and a rate-limited refresh. For each case, require a checkout record that states which rule produced the price. The winning platform is the one that meets that evidence requirement within the operating time the business can afford.

## References

- [LaunchDarkly documentation](https://launchdarkly.com/docs/)
- [Unleash documentation](https://docs.getunleash.io/)
- [Statsig documentation](https://docs.statsig.com/)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [MDN AbortController reference](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
- [MDN Retry-After reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Retry-After)

If this boundary fits your checkout workflow, start with the API conventions and discovery guidance in the [Infrai documentation](https://docs.infrai.cc/).
