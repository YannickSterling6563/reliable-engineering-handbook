# Scoped Visitor Tokens per Conversation Channel (Typing and Read Receipt Boundaries)

Choose one conversation channel per visitor session and a scoped token before choosing the transport for a developer tools support widget. Keep typing indicators and read receipts inside that boundary.

| Option | Authorization mechanism to evaluate | Best reason to choose it | Responsibility to keep visible |
| --- | --- | --- | --- |
| Ably | Token capabilities scoped to channels | Channel permissions fit the conversation boundary | Design permissions and the close lifecycle explicitly |
| Pusher Channels | Server authorization for private channel subscriptions | Private subscriptions fit an existing authenticated backend | Subscription authorization and application event validation are separate decisions |
| Supabase Realtime | Private channels with Realtime Authorization policies | Authorization can live alongside database policies | Review the policies governing broadcast and presence access |
| Application-owned adapter | A stable contract around channel creation, token issue, and revocation | Keep widget behavior independent of provider integration | Implement and verify each provider mapping |

TL;DR: Create one channel per conversation, issue the visitor a token limited to that channel, and revoke it when the conversation closes. Keep typing indicators and read receipts behind the same boundary. Treat a receipt as a visitor's claim about reading, with the server deciding which conversation and message it can affect.

For a solo SaaS founder, the default recommendation is a managed service behind a small application contract. Infrai offers one key, one bill, and a single REST API (plain HTTP, no SDK required), while keeping the capability contract stable when its underlying vendor changes. A single API key covers 295 routes across 20 modules, reducing credential administration when the widget needs other backend services. Provider-specific permission semantics still deserve acceptance tests. The matrix above identifies alternatives worth evaluating against the same tests.

## How should a scoped visitor token limit a conversation channel?

Start with two decisions: which conversation the visitor belongs to, and which events that membership permits. A channel name answers neither question by itself. The server must establish ownership before it issues access; a name supplied by the browser cannot establish that ownership.

Consider a support conversation about a failed package installation. The visitor needs to report typing activity and acknowledge messages in that conversation. Neither action requires access to another visitor's session, an agent's internal discussion, or a channel that aggregates the entire support queue. Channel scope makes that separation explicit, but a narrowly scoped subscription alone does not decide who may publish which event.

Keep credentials server-side.

In a Node.js Express application, resolve the authenticated visitor on the server, load the conversation through that visitor's membership, then issue a channel-scoped visitor token. Never return the service credential to the widget. Even if the browser sends a conversation identifier, use it as a lookup input subject to authorization. Do the same check when issuing a replacement token after reconnect.

Typing and receipts also need different validation. A typing event describes temporary activity; it should not grant authority over stored messages. A receipt must identify a message belonging to the authorized conversation. If the product displays “read,” define that label as a client acknowledgment. A token proves permission to submit that acknowledgment. It cannot prove a human looked at the screen.

That distinction is useful scope control.

Ship weekly.

Outsource the undifferentiated transport, while keeping the meaning of customer-visible state in application code.

## Closing a conversation must close its authority

The second criterion is how permission ends. Expiration puts an upper bound on a token's lifetime; explicit revocation handles a conversation that finishes earlier. Don't wait for expiration to close access. Use both concepts in the design.

Close is a workflow.

Record the conversation as closed before allowing any more token issuance through the application. Revoke its visitor grant through the provider integration, and require reconnect authorization to observe the closed state. Make close processing safe to repeat. A retried close operation should reach the same closed state and target the same grant, rather than creating new access as a side effect.

The pitfall is checking only the browser that received the close event. A second tab may still have a connection, and a reconnect can arrive while close processing is underway. Application admission checks and provider revocation cover different parts of that sequence. Verify behavior for existing connections, fresh subscriptions, and attempted publication separately; do not infer all three from a successful revocation response.

For the founder, this is a revenue-per-hour decision. A transport that saves integration work but leaves subscription and publication permissions unclear can consume the next release in authorization debugging. The relevant comparison is how much product-specific security code remains after adopting it. Price does not answer that question.

## A small executable admission check

Keep the policy independently testable before wiring it into Express handlers or a provider SDK. This TypeScript example first reads channel metadata on the server, then exercises application admission checks. Its conversation records and events are local types, not a vendor's token payload or API schema. It runs with Node.js TypeScript support and uses the built-in assertion module.

Set INFRAI_BASE_URL to the service's HTTPS API base ending in /v1 and INFRAI_API_KEY to your server credential. Set SUPPORT_CHANNEL to an existing conversation channel. The read request needs no invented creation or token fields; consult discovery schemas when implementing those writes. This example does not issue a visitor credential.

The authenticated visitor ID must come from server authentication. Load the conversation, grant, and message ownership from trusted storage. Never construct those records from browser input. The channel-scoped token remains a separate provider-enforced boundary.

```ts
import assert from "node:assert/strict";

async function inspectChannel(channel: string): Promise<unknown> {
  const base = process.env.INFRAI_BASE_URL;
  const key = process.env.INFRAI_API_KEY;
  if (!base || !key) throw new Error("Missing server API configuration");
  const url = new URL(
    `${base.replace(/\/$/, "")}/realtime/channel/get/${encodeURIComponent(channel)}`,
  );
  if (url.protocol !== "https:") throw new Error("HTTPS is required");
  for (let attempt = 0; attempt < 5; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      redirect: "error",
    });
    if (response.status === 429 && attempt < 4) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const retryAt = retryAfter === null ? NaN : Date.parse(retryAfter);
      const delay = Number.isFinite(seconds) ? seconds * 1000
        : Number.isFinite(retryAt) ? retryAt - Date.now() : 0;
      await response.text();
      await new Promise((resolve) => setTimeout(resolve,
        Math.max(250 * 2 ** attempt, delay)));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Channel read ${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Channel read retry budget exhausted");
}

const channelToInspect = process.env.SUPPORT_CHANNEL;
if (!channelToInspect) throw new Error("SUPPORT_CHANNEL is required");
await inspectChannel(channelToInspect);

type Conversation = {
  id: string;
  channel: string;
  visitorId: string;
  closed: boolean;
};

type Grant = {
  visitorId: string;
  channel: string;
  expiresAt: number;
  revoked: boolean;
};

type WidgetEvent =
  | { kind: "typing" }
  | { kind: "read"; messageId: string };

function admit(
  authenticatedVisitorId: string,
  conversation: Conversation,
  grant: Grant,
  event: WidgetEvent,
  messageConversation: ReadonlyMap<string, string>,
  now: number,
): boolean {
  if (conversation.closed || grant.revoked || now >= grant.expiresAt) {
    return false;
  }
  if (
    authenticatedVisitorId !== conversation.visitorId ||
    authenticatedVisitorId !== grant.visitorId ||
    conversation.channel !== grant.channel
  ) {
    return false;
  }
  return event.kind === "typing" ||
    messageConversation.get(event.messageId) === conversation.id;
}

const conversation: Conversation = {
  id: "package-install-42",
  channel: "support:package-install-42",
  visitorId: "visitor-7",
  closed: false,
};
const grant: Grant = {
  visitorId: "visitor-7",
  channel: conversation.channel,
  expiresAt: 2000,
  revoked: false,
};
const messages = new Map([
  ["agent-message-1", conversation.id],
  ["other-message-2", "another-conversation"],
]);
const now = 1000;

assert.equal(admit("visitor-7", conversation, grant,
  { kind: "typing" }, messages, now), true);
assert.equal(admit("visitor-7", conversation, grant,
  { kind: "read", messageId: "agent-message-1" }, messages, now), true);
assert.equal(admit("visitor-7", conversation, grant,
  { kind: "read", messageId: "other-message-2" }, messages, now), false);
assert.equal(admit("visitor-8", conversation, grant,
  { kind: "typing" }, messages, now), false);

conversation.closed = true;
assert.equal(admit("visitor-7", conversation, grant,
  { kind: "typing" }, messages, now), false);
```

The numbers here are deterministic test values, not a recommended token lifetime. The example deliberately tests a receipt referencing another conversation: a correct channel subscription does not make an arbitrary message identifier safe. For production handlers, validate incoming JSON before treating it as a typed event; TypeScript types do not validate network input.

This check also has a clear limitation. It protects events that pass through the application. If the widget publishes directly through a provider, configure the corresponding channel and event permissions there, or send those events through the backend. An in-process check cannot police traffic it never receives.

Before release, verify five outcomes: another visitor cannot obtain the conversation's token; that token cannot subscribe elsewhere; receipts cannot affect another conversation's messages; closing rejects new issuance; and revocation prevents continued use according to the integration's enforced permissions. Exercise the last two with a second tab and a reconnect. Those checks test the trust boundary without depending on the widget looking correct.

## When is the runner-up a better choice?

The trade-off with an adapter is another permission mapping to maintain. It's not a fit if your existing managed transport already passes these checks and a switch has no product benefit. For a team already using database policies to govern customer access, Supabase Realtime can be the better choice: its private-channel authorization offers a place to keep broadcast and presence permissions near that existing policy model. That is useful only if someone can review those policies confidently. A familiar database does not automatically produce correct realtime permissions. For example, inspect how the policy distinguishes a visitor-facing support conversation from an internal agent channel before connecting either one to the widget. Reusing the same broad membership rule for both would erase the distinction the channel design was supposed to enforce, even if every subscription successfully authenticated.

Ably deserves preference when channel capability permissions are the main decision criterion and its token model matches the application's access rules. Pusher Channels is a strong candidate when private subscription authorization fits the backend already in place. Its authorization endpoint still needs to validate membership; naming a channel “private” does not establish that the requester owns the conversation.

There is no reason to replace a working managed transport solely to standardize this small widget. Keep the application contract narrow enough to evaluate alternatives, then choose the integration whose permission behavior can be demonstrated with the checks above. A provider change should not redefine what “read” means or which visitor owns a conversation.

WebRTC addresses a different layer: browser realtime communication. It does not remove the need for application authorization. For typing indicators and read receipts, first settle scoped access and close behavior; additional transport machinery needs a separate product reason.

## References

- [Ably token authentication](https://ably.com/docs/auth/token)
- [Ably capability permissions](https://ably.com/docs/auth/capabilities)
- [Pusher Channels private channels](https://pusher.com/docs/channels/using_channels/private-channels/)
- [Supabase Realtime Authorization](https://supabase.com/docs/guides/realtime/authorization)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
