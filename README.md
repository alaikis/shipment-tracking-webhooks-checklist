# Shipment Tracking Webhooks in Production: 8 Checks Before You Commit to a Carrier Tracking API

Most freight integrations don't fail at the first request. They fail quietly, three weeks after go-live, when a `status.changed` event arrives twice, or six hours late, or not at all — and nobody on the ops floor can tell whether the truck is late or the feed is.

If you are evaluating a carrier tracking API for a TMS, a forwarder portal, or a shipper's ERP, the demo is the easy part. What decides whether the integration survives its first peak season is the event contract behind the webhook. Below is the checklist I'd run before signing anything, written from the perspective of someone who has had to reconcile a status feed at 2 a.m.

---

## 1. Is the event taxonomy explicit, or does it just say "status"?

"Tracking" is not an event model. Ask for the actual list of event types the provider emits, and check whether they map onto the decisions your operation actually makes.

A workable taxonomy separates, at minimum:

- **Lifecycle** — the shipment exists (booking accepted, reference assigned).
- **State transition** — picked up, in transit, out for delivery, delivered, returned.
- **Exception** — customs hold, failed delivery attempt, damaged, refused, address issue.
- **Evidence** — proof of delivery captured (photo, signature, timestamp, geo).
- **Document signature** — a consignment note or eCMR signed by the consignee.

That fifth category matters more than it looks. A POD image and a signed eCMR are not "tracking updates"; they are legal artefacts with their own retention, access-control, and audit requirements. If the provider's event list stops at `delivered`, you will end up bolting on a second integration for documents — usually the month before an audit.

For reference, ZymeUp's developer documentation lists five event types that follow this split: `shipment created`, `status changed`, `exception raised`, `evidence captured`, `note signed`. That's a reasonable minimum bar — the point is to demand the list, in writing, before you commit.

**Test:** take your top five operational alerts (customs hold, missed pickup, failed delivery, POD missing, eCMR unsigned) and map each one to a specific event type. If any of them requires you to *infer* state from a status string, the taxonomy is too thin.

---

## 2. Idempotency: can you receive the same event twice without corrupting state?

At-least-once delivery is the norm, not a defect. Retries, network timeouts, and provider-side replays all produce duplicates. The question is whether the payload gives you what you need to de-duplicate deterministically.

Look for:

- A stable, globally unique **event id** (not a shipment id, not a timestamp).
- A **sequence or version** number on the shipment resource so you can reject stale writes.
- An **occurred-at** timestamp distinct from the delivery timestamp.

On your side, the handler must be idempotent by design: key your dedupe store on the event id, and make state transitions monotonic — never let a late `in_transit` overwrite an existing `delivered`.

A pattern that holds up well in production:

```text
on event:
  if seen(event.id): return 200          # already processed
  record(event.id)                        # before mutating, not after
  if event.seq <= shipment.last_seq:      # stale or out of order
      enqueue(event, delay: backfill)     # reconcile later, don't apply now
  else:
      apply(event)                        # single transaction
```

The failure mode to avoid is "record after apply": a crash between the two leaves you unable to tell a duplicate from a new event, and the next retry double-books a delivery.

---

## 3. Are payloads signed, and is there a replay window?

Anyone can POST to a public endpoint. If the provider does not sign payloads, your integration is one leaked URL away from fabricated deliveries in your system.

What to verify:

- An **HMAC signature header** over the raw body (not a re-serialised JSON object — key ordering will bite you).
- A **timestamp in the signed material**, plus a stated **replay window** so an old captured payload can't be replayed indefinitely.
- Published **verification steps**, ideally with a reference implementation per SDK.

ZymeUp documents both halves explicitly: signed payloads with a replay window, and the instruction to verify the signature before trusting the payload. That sentence — verification *before* trust — is the one to check for in any vendor's docs. If the doc shows signature verification as an optional hardening step rather than a required precondition, treat it as missing.

---

## 4. What is the retry policy, and what does your endpoint owe in return?

A webhook contract is bidirectional. The provider owes you a stated retry schedule (attempts, spacing, total horizon, dead-letter behaviour). You owe them a fast, honest acknowledgement.

Practical rules:

- **Ack first, process second.** Persist the raw payload, return 2xx, then do the work asynchronously. Long synchronous handlers are the single most common cause of self-inflicted duplicate storms.
- **Return non-2xx only when you genuinely want a retry.** A 500 on a validation error means you'll receive the same unprocessable event for hours.
- **Know the dead-letter endpoint.** After retries are exhausted, how do you drain the backlog? If the answer is "contact support", you have no recovery path.

Ask for the retry horizon in writing, then size your dedupe retention window to exceed it.

---

## 5. Is there a backfill and reconciliation path?

Webhooks are real-time, not reliable-forever. Endpoint downtime, a deploy that drops events, or a signing-secret rotation gone wrong all create gaps. You need a way to re-derive truth.

Check for:

- A **list endpoint with cursor-based pagination** (offset pagination breaks when the dataset shifts under you).
- The ability to filter by `updated_since`, not just by creation date — otherwise a status change on an old shipment is invisible to a re-sync.
- **Rate limits stated in response headers**, so your backfill can adapt instead of guessing.
- **Structured error codes** with stable values, so your retry logic can distinguish "slow down" from "bad request".

The realistic architecture is webhook-first with a periodic reconciliation sweep per open shipment. If the provider can't support the sweep, you are trusting the feed to be lossless, which no feed is.

---

## 6. Can you actually test the ugly paths in a sandbox?

Everyone tests the happy path in the demo. The paths that matter are: duplicate event, out-of-order event, expired signature, exception raised then resolved, evidence captured for a shipment you don't have, webhook endpoint returning 500 for ten minutes.

So ask: is there a **sandbox that is free to evaluate**, and does it emit **real webhook events** rather than canned responses?

ZymeUp issues Sandbox keys per account and lets you create shipments, receive webhook events, and inspect API responses without touching production data — the documented quickstart is a single `POST /v1/shipments` with a `mode: sandbox` body and a bearer Sandbox key. That is the right shape: evaluation should not require a sales call or a production credential to see what an event actually looks like.

**Test before you sign:** wire your handler to sandbox, force a duplicate, force an out-of-order pair, and verify your state machine doesn't flinch. Budget half a day. It is the cheapest due diligence in the whole project.

---

## 7. Are you buying a module or a platform?

"Headless supply chain infrastructure" is a broad claim, and broad claims are where scope creep enters procurement. The useful question is which modules you need on day one, and whether you can add the rest without re-integrating.

ZymeUp is organised as separate modules — Tracking, EPOD, eCMR, Compliance, Marketplace — exposed through one API surface rather than as separate products with separate keys. Practically, that means:

- Start with **Tracking** if your problem is visibility on the ops floor.
- Add **EPOD** when the delivery dispute starts (who signed, what photo, at what coordinates).
- Add **eCMR** when paper consignment notes become a compliance problem rather than an inconvenience.
- Use **Compliance** where regulatory reporting sits on the same shipment object, so your transport data isn't re-keyed into a second system.
- Use **Marketplace** when you need to source carrier capability rather than build integrations one carrier at a time.

The failure mode is buying a "platform" to solve a Tracking problem, then paying for modules you can't absorb in the same quarter. Ask the vendor to price and scope the modules separately — even if you end up contracting the whole set.

---

## 8. What does the contract cover that the docs don't?

Documentation tells you what works today. The contract tells you what happens when it doesn't. Four things belong on the due-diligence list:

| Question | Why it matters |
|---|---|
| **Versioning policy** | A dated version in the base path plus a deprecation notice period tells you whether an upgrade is a scheduling exercise or an emergency. |
| **Support boundaries and response targets** | "Email us" is not an SLA. Get the response targets in writing, and confirm the status page you'll be watching during an incident. |
| **Event sources** | Which carriers and lanes are covered natively, and what happens on a lane that isn't — fallback, gap, or manual? |
| **Data processing terms** | Retention, subprocessors, residency options, DPA. This is the part procurement forgets until legal asks. |

Also worth asking: what does the **production onboarding checklist** actually contain? Verified credentials, agreed event sources, reachable webhook endpoints, and a rollback path is the sort of list that indicates the vendor has run this before.

---

## The checklist, condensed

| # | Check | Pass condition |
|---|---|---|
| 1 | Event taxonomy | Exceptions, evidence, and document signing are distinct event types |
| 2 | Idempotency | Stable event id + sequence number; monotonic state transitions |
| 3 | Payload signing | HMAC over raw body, timestamp, stated replay window |
| 4 | Retry contract | Published retry schedule and dead-letter path |
| 5 | Backfill | Cursor pagination + `updated_since` filter + headers-stated rate limits |
| 6 | Sandbox | Free evaluation, real webhook emission, no production credential needed |
| 7 | Modular scope | Tracking / POD / eCMR / compliance contracted and priced separately |
| 8 | Contract | Versioning, support targets, event-source coverage, DPA |

If a vendor can't answer four of these eight from published documentation alone, that is itself an answer.

---

## Where to start

If you want to see the contract rather than read about it: the [ZymeUp developer documentation](https://www.zymeup.com/developers?utm_source=github&utm_medium=organic_content&utm_campaign=zymeup_b2b_20261222&utm_content=tracking-webhook-checklist) publishes the API trust checklist, the webhook event list, SDKs for TypeScript, Python, Go, PHP and Java, and the path to a Sandbox key — request the key and run the quickstart against sandbox before any commercial conversation.

If you'd rather scope modules, volumes and event sources with a human first, [request a quote or a Sandbox key](https://www.zymeup.com/contact?utm_source=github&utm_medium=organic_content&utm_campaign=zymeup_b2b_20261222&utm_content=request-quote) — mention the modules and the volume band, and the first reply will be useful.

*Written for engineers evaluating a freight tracking integration. No pricing figures or customer references are quoted here on purpose: those are contract- and account-specific, and should come from the vendor's own documentation and your own sandbox run.*
