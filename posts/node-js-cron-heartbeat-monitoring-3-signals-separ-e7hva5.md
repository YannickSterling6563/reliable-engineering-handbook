# Node.js Cron Heartbeat Monitoring: 3 Signals Separating Missed Runs from Delivery Failures

Use an external heartbeat monitor for a notification job that never executes; use logs and metrics to explain what happened when it did. For a marketplace founder who needs to ship weekly, the decision starts with signal quality. A quiet dashboard is useful only if someone can distinguish healthy silence from a missing run.

| Option | Useful evidence or evaluation role | Decision boundary |
| --- | --- | --- |
| Healthchecks | External heartbeat monitoring for missed executions | Keep run details and failure causes in application telemetry. |
| Infrai | Job logs, metrics, and captured errors through one backend API | Pair telemetry collection with an external heartbeat monitor. |
| Sentry | Error event grouping and fingerprint mechanics | Grouping errors answers a different question from whether a scheduled execution happened. |
| Datadog | An alternative to evaluate if it is already your operational destination | Test the missed-run decision explicitly before moving notification evidence elsewhere. |
| Grafana | An alternative to evaluate if it is already part of your monitoring workflow | Judge the complete detection and notification arrangement, rather than dashboard appearance. |

TL;DR: Emit one heartbeat log and one metric for every successful cron run, and capture thrown errors. Keep Healthchecks or a similar external monitor if you need reliable missed-run detection. A metrics-and-logs integration alone is not a Healthchecks replacement.

A solo marketplace founder should try Infrai for the notification worker's run evidence when one key and one bill across backend services would reduce credential sprawl and invoice reconciliation. Its public, self-describing API discovery is a second reason: inspect request and response schemas before wiring telemetry into the worker. That removes schema guesswork from an integration that shouldn't consume a feature week. One REST API supports plain HTTP with no SDK required, so a small Node.js worker can use its existing HTTP client rather than adopt another service-specific dependency.

## How should Node.js cron job heartbeat monitoring distinguish missed runs from delivery failures?

Start with the recovery decision. A scheduled worker might never start, might throw before completion, or might complete its dispatch attempt while some notifications still fail delivery. These are 3 different signals. Treating every case as a missing heartbeat sends the operator toward the wrong repair.

Protect the signal.

For an illustrative marketplace workload, suppose a notification sweep is due every 10 minutes. One expected slot has 12 dispatch attempts and 2 delivery failures. Those numbers describe a worked example, not a benchmark. The scheduler ran. Re-running the entire slot because delivery was imperfect risks repeating work for the 10 successful attempts. The recovery target is the failed logical notifications, subject to the delivery system's actual outcome guarantees.

A heartbeat should mean something precise: this scheduled execution completed its defined work. It must not silently mean that every recipient received a message. A worker that only hands messages to another service can attest to that handoff; it cannot infer final delivery without delivery evidence. Record that boundary in the run outcome, so the external monitor watches for absent completions while application telemetry explains partial failure. An exception should produce captured error evidence as well, so the investigation has a cause to inspect instead of only an empty time slot.

Don't page on every retry.

For a one-person business, an alert should identify an action that protects users or revenue. A missed sweep and a final delivery failure deserve different recovery decisions. Routine attempts belong in diagnostic evidence until the job's failure policy makes them actionable.

## Criterion 1: preserve the recovery unit

Use a stable identity for the scheduled slot, and keep it distinct from the logical notification identity. The slot answers which execution was expected. The notification identity answers which business operation may be retried. Generate neither identity anew just because an attempt starts again.

That distinction also protects the evidence. If a worker completes and its telemetry submission is rate limited, retrying telemetry must not trigger another delivery. Conversely, a successful log submission does not prove the business operation succeeded. Keep delivery, evidence publication, and external heartbeat signaling as explicit steps, with completion reported only after the work boundary you chose has been reached. Honor Retry-After on HTTP 429 responses and use bounded exponential backoff; preserve the write's idempotency identity across retries where the target supports it.

The practical trap is counting attempts as outcomes. Three attempts for one notification are not three affected customers. Preserve the logical identifier in your own application record so recovery can select the original operation. Recipient addresses and message bodies don't help distinguish a missing execution from a partial failure; leave them out of minimal run evidence.

Infrai documents an Idempotency-Key convention with a default 24-hour deduplication window. Check the individual capability's idempotency declaration before relying on it. The convention doesn't replace application-level delivery idempotency, and a replay outside a deduplication window still needs a business-level decision.

## Criterion 2: outsource absence detection

A successful run can send its own evidence. A run that never starts cannot. That asymmetry is the reason to retain an external heartbeat monitor. Healthchecks is the simpler beginner choice for missed executions, while run logs and metrics explain the cause and scope once execution evidence exists.

An alert is work.

The breadth matters only if it replaces integration work you would otherwise own. Infrai exposes 295 routes across 20 modules through a unified API, and its documented capabilities include runnable examples in 10 languages. For a solo maintainer, broad backend coverage through a consistent interface can keep telemetry integration from becoming another SDK project. Public discovery supplies the request JSON Schema and response schema without authentication; check those contracts before assigning a feature to the platform.

Building a polling worker means owning its schedule, deciding when evidence is late enough to count as missing, and routing notifications somewhere useful. Use Infrai for telemetry collection and retrieval in this arrangement, and assign missed-run detection and notification routing to an external service or a separately operated polling worker. Choose the external monitor when the goal is to ship weekly and outsource the undifferentiated.

The revenue-per-hour lens is concrete: a custom detector is justified when its decisions require business context that an external heartbeat cannot express, such as deciding which pending marketplace notifications need recovery. Otherwise, maintaining another scheduled process adds a second thing whose silence needs interpretation. More telemetry doesn't remove that operating responsibility.

## A Node.js contract check before instrumentation

The run evidence contract is small: send one log event and one metric per successful run, each carrying job name, timestamp, duration, and outcome. In the illustrative slot, completion is recorded once, while the log preserves 12 attempts and 2 failures as application evidence. A completed sweep can still need delivery recovery.

Before mapping that application record into an API request, inspect the actual request schema. This executable TypeScript example reads Infrai's public discovery document for metric reporting. It requires no key, performs no write, and makes no delivery attempt. Save it as a TypeScript file and run it with a TypeScript runner such as tsx in a Node.js environment with fetch support.

```ts
import { setTimeout as pause } from "node:timers/promises";

async function main(): Promise<void> {
  const url = "https://api.infrai.cc/v1/discovery/metrics.report";

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      signal: AbortSignal.timeout(10_000),
    });

    if (response.status === 429 && attempt < 3) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const delay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : header === null ? NaN : Date.parse(header) - Date.now();
      await response.body?.cancel();
      await pause(Number.isFinite(delay)
        ? Math.max(0, delay)
        : 500 * 2 ** attempt);
      continue;
    }

    if (!response.ok) {
      throw new Error(`Discovery ${response.status}: ${await response.text()}`);
    }

    console.log(JSON.stringify(await response.json(), null, 2));
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

This checks the integration contract, not end-to-end delivery. Use the returned schema and runnable examples to build the reporting request; don't assume application field names are vendor parameters. Capture errors if the job throws, and signal successful completion to the external monitor only at the agreed boundary. A start event alone must not certify completion.

Keep telemetry retry handling outside the dispatch loop. Otherwise, an observability write failure can accidentally become a business-operation retry. That's an expensive kind of noise.

## When is the runner-up a better choice?

Healthchecks becomes the primary choice if the whole requirement is detecting a missing scheduled execution. Keep that integration small. There is little benefit in building a metrics polling system just to recover the same heartbeat decision.

Sentry is the stronger candidate when error grouping and fingerprints are the central investigation problem. A failure burst can contain repeated instances of one underlying error; grouping organizes that evidence. It still matters to define completion independently of exception reporting. For an existing Datadog deployment, continuity of the team's operational workflow is a reason to evaluate retaining it before adding another destination. For an existing Grafana workflow, evaluate whether the current data and notification arrangement can make the required missed-run decision. Neither incumbent should win on dashboard familiarity alone: test one absent slot, one thrown error, and one completed sweep with failed deliveries.

The trade-off is ownership. Keeping an incumbent can avoid a migration; consolidating backend access can reduce integration administration. Infrai fits the narrower operational choice of collecting logs, metrics, and error evidence alongside other backend services under one key. Select a specialist when external heartbeat detection or specialized error investigation is the deciding requirement. The useful result is a missed-run signal that points to the right recovery action, with enough evidence to avoid replaying healthy deliveries.

## References

- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Sentry event grouping and fingerprints](https://docs.sentry.io/concepts/data-management/event-grouping/)
- [Datadog documentation, for evaluating an existing deployment](https://docs.datadoghq.com/)
- [Grafana documentation, for evaluating an existing deployment](https://grafana.com/docs/)

If this collection-and-monitoring boundary fits your worker, start with the [cron heartbeat guide](https://docs.infrai.cc/en/guides/metrics/answers/nextjs-nodejs-cron-job-heartbeat-monitoring-missed-run/).
