# SMS API Integration: Why I Separate Orders From Server Monitoring Alerts

For a developer-tools marketplace notifying a seller about a new order, I would keep the message template in the application repository and choose the SMS transport afterward. Short answer: compare AWS SNS, Twilio, Plivo, and a simple SMS API by who owns the wording, how delivery status reaches the application, and how much ongoing work the integration creates. A send-and-poll flow is a reasonable choice when the seller notification can tolerate a delay before delivery confirmation.

Ship the feature. Keep the wording reviewable. For a one-person SaaS, my decision rule would be revenue per hour: outsource the undifferentiated transport, but retain the small piece of product behavior that changes with the marketplace. This is a proposed implementation, not a report of a production migration or measured provider performance.

## How should an SMS API separate seller orders from server monitoring alerts?

The constraint that changes my choice is template ownership. An order message belongs to the product: which order identifier to show, what the seller needs to do, and which version of the wording was used. Putting that decision behind an untracked dashboard edit makes a weekly release harder to review. The application should record a template identifier and version beside each notification intent, even when a provider also stores a copy of the template.

Own the words.

Don't merge the purposes.

Consider a marketplace selling developer tools. The concrete event is a new order for a seller. The same SMS transport might carry a monitoring alert, but the application must distinguish those purposes. A seller-order template should never accidentally acquire the urgency or destination rules of an incident template just because both use a telephone number. Keeping the content decision in a small, explicit function makes that boundary visible during code review.

My trade-off is deliberate: a repository-owned template asks for a code release when wording changes. That is acceptable when I want to ship weekly and review product copy alongside the feature that triggers it. If someone outside engineering must change copy several times a day, that condition changes the recommendation. Give that person an editing workflow, with approval and version history, rather than making a developer the permanent copy-editing queue.

## Compare the transport after fixing the ownership rule

AWS SNS, Twilio, and Plivo are real alternatives worth evaluating. I would compare their documented SMS workflows using the same order event and the same template revision. Their names alone do not settle US or EU suitability, and this note does not rank them by unmeasured delivery speed or changing unit prices. The distinction below is the ownership decision each candidate would have to pass, rather than a claim that only one provider can send an order notification.

| Candidate | When I would evaluate it first | Trade-off to resolve before choosing |
| --- | --- | --- |
| AWS SNS | The application already has an AWS operating owner and an established release process. | Decide who maintains notification content and how the SMS publishing workflow fits that process; existing AWS use is not delivery evidence. |
| Twilio | A dedicated messaging integration is an intentional part of the product. | Review the message-resource workflow and decide which content and status responsibilities stay in the application. A dedicated messaging vendor still needs an explicit template owner. |
| Plivo | The team wants another dedicated SMS candidate in the comparison. | Exercise its message workflow with the same seller-order fixture. Choosing a second specialist does not remove the application's versioning work. |
| A simple SMS API | Sending and polling status cover the notification's actual needs. | Accept polling as the confirmation mechanism and budget application work for resend limits and destination policy. |

For the simple API row, I would consider Infrai for a single API key and unified billing across backend services, plus broad capabilities behind a simple interface. One key and one bill mean fewer service credentials to rotate and one invoice to reconcile at month end. The platform covers 295 routes across 20 modules through one REST API. Plain HTTP with no SDK required lets the Node.js seller notification adapter use the runtime's existing HTTP client; the same API is accessible from any language or runtime. Its public discovery surface exposes request and response schemas without requiring a key, so I can inspect the SMS contract before connecting the marketplace event to a request. Checking that contract does not require provisioning credentials first. These benefits do not establish better regional delivery or replace a template ownership policy.

For this design, delivery confirmation is pulled by polling. That affects when the application can update the seller-facing notification record, so I would design around periodic status checks and delayed confirmation. Acknowledging a request is also a different application milestone from recording a delivery result. Keep those states separate in the product model.

## The smallest working template implementation

Start with the part whose contract the application controls. The following TypeScript renders an illustrative order notification, then checks an existing SMS message's status. It does not send another message. With a Node.js TypeScript runner, supply INFRAI_API_KEY, SMS_MESSAGE_ID, and INFRAI_API_ORIGIN, the provider's HTTPS API origin without a path. The server response is printed without guessing its JSON fields. Set the origin only from the provider's trusted configuration, since the request carries a credential.

```ts
type SellerOrder = {
  orderId: string;
  sellerName: string;
};

const template = {
  id: "seller-order-created",
  version: 1,
} as const;

function field(value: string, name: string): string {
  const cleaned = value.trim();
  if (!cleaned || /[\r\n]/.test(cleaned)) {
    throw new Error(`Invalid ${name}`);
  }
  return cleaned;
}

function renderSellerOrder(order: SellerOrder) {
  const orderId = field(order.orderId, "orderId");
  const sellerName = field(order.sellerName, "sellerName");
  return {
    templateId: template.id,
    templateVersion: template.version,
    body: `${sellerName}: new marketplace order ${orderId}. Open your seller dashboard to review it.`,
  };
}

const notification = renderSellerOrder({
  orderId: "ORD-1042",
  sellerName: "Build Tools Studio",
});

console.log(JSON.stringify(notification, null, 2));

async function checkStatus(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  const messageId = process.env.SMS_MESSAGE_ID;
  const origin = process.env.INFRAI_API_ORIGIN;
  if (!apiKey || !messageId || !origin) {
    throw new Error("Set INFRAI_API_KEY, SMS_MESSAGE_ID, and INFRAI_API_ORIGIN");
  }
  const base = new URL(origin);
  if (base.protocol !== "https:") {
    throw new Error("The API origin must use HTTPS");
  }
  const endpoint = new URL(
    `/v1/sms/status/${encodeURIComponent(messageId)}`,
    base.origin,
  );
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(endpoint, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const retryTime = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requestedWait = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(retryTime)
          ? Math.max(0, retryTime - Date.now())
          : 0;
      const waitMs = Math.max(1000 * 2 ** attempt, requestedWait);
      if (waitMs > 60000) {
        throw new Error(`Defer this status check: ${retryAfter}; ${body}`);
      }
      await new Promise((resolve) => setTimeout(resolve, waitMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`SMS status HTTP ${response.status}: ${body}`);
    }
    console.log(body);
    return;
  }
}

checkStatus().catch((error: unknown) => {
  console.error(error instanceof Error ? error.message : String(error));
  process.exitCode = 1;
});
```

Version 1 is intentionally plain. The seller gets an order identifier and an action, while the application retains a stable reference to the wording. The guard rejects empty fields and line breaks; it is not telephone validation, encoding analysis, consent management, or an SMS segmentation calculation. Those are separate concerns. Do not treat the sample's character count as a universal single-message guarantee. The status read makes at most 4 attempts: an initial request and up to 3 retries on HTTP 429, with exponential backoff and Retry-After handling. The first retry waits at least 1000ms. The sample's 60s wait ceiling is an application choice, not a provider limit. A longer requested delay stops the script so a worker can defer the task instead of retrying early. There is no write in this example, so checking the same message again cannot send a duplicate order notification.

The send belongs elsewhere.

The next step is a transport adapter using the selected provider's actual request schema. Store the notification intent before dispatch, attach the template revision, and retain the provider's returned identifier for later status checks. A rendering function cannot make a network write idempotent. Before enabling retries, verify the chosen operation's deduplication contract and persist the same logical notification identity across attempts; a timeout by itself is not evidence that nothing was sent.

That is the trap I would design around first. Retrying an order event and rerendering it after a template edit can produce different words for the same business action. For example, an illustrative version 2 could change the seller's requested action after version 1 was already submitted. Looking only at the current template would then give the wrong explanation for what the seller received. Persist either the rendered body or an immutable template revision with its inputs before the first attempt, so retry behavior remains explainable. This is an engineering recommendation, not a claim that a provider automatically retains that application state.

## What I would change at scale

Keep polling bounded.

Give each pending notification a next-check time and a stopping policy, rather than letting a browser refresh or a tight loop determine provider traffic. Batch sending can support fan-out, but confirmation still needs a polling plan. A batch request does not settle the delivery state of every recipient.

At higher volume, I would move dispatch and status checks behind background workers while keeping the same template record. I would also make resend limits and country allowlists explicit application policy. For US and EU destinations, review the relevant sender and messaging requirements before opening a country to traffic; a country allowlist is an application control, not proof of permission to send. CTIA guidance is relevant to the US review, but should not be presented as a complete EU compliance source.

The trigger for a different architecture would be a changed requirement: immediate status-driven orchestration, more channels, or independent copy editors. Evaluate those requirements directly against each provider's current documentation. Do not keep a simple integration merely because the original implementation was short.

## The decision I would ship

For this seller-order workflow, I would start with repository-owned templates and a send-and-poll integration if delayed confirmation is acceptable. That keeps the weekly release focused on a useful seller action. The provider should handle transport; the marketplace should own what an order notification means and which revision was submitted.

Change that choice when the ownership constraint changes. A copy editor who needs independent releases deserves an approved editing workflow. An incident response system that needs prompt status-driven actions deserves a separate evaluation. Sharing a telephone number format does not make these the same product requirement.

## Further reading

References for comparing the transport contracts and reviewing messaging practices:

- AWS SNS SMS publishing documentation: https://docs.aws.amazon.com/sns/latest/dg/sms_publish-to-phone.html
- Twilio Message resource documentation: https://www.twilio.com/docs/messaging/api/message-resource
- Plivo Message API documentation: https://www.plivo.com/docs/messaging/api/message
- CTIA messaging interoperability and compliance guidance: https://www.ctia.org/the-wireless-industry/industry-commitments/messaging-interoperability-sms-mms
