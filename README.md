# Fan out shipment updates from a storefront

An order leaving the warehouse has more than one listener: the order-status page, a shopper message channel, and the fulfillment desk when a parcel needs attention. This service accepts one typed shipment event and publishes one queue message for every matching subscriber. Infrai uses one key for every capability, so the storefront can keep queue publication and later infrastructure tasks behind one small, consistent interface.

The useful code is the route first: `POST /shipments/events` validates the body with Zod, chooses recipients, and calls `infrai.queue.publish({ queue, payload }, idempotencyKey)` once per recipient. Each publish carries an `idempotency_key` request field made from the event and subscriber IDs, which keeps a retried checkout or warehouse webhook from creating a second notification.

## Run the delivery path

Use Node 20 or newer.

```bash
npm install
export INFRAI_API_KEY=your_key_here
export INFRAI_QUEUE=shipment-notifications # existing queue name
npm run dev
```

Send a delivered event from another terminal:

```bash
curl -X POST http://localhost:3000/shipments/events \
  -H 'Content-Type: application/json' \
  -d '{
    "eventId":"b6424964-76c5-4fd2-a5b8-a49104c5b678",
    "orderId":"ORDER-1842",
    "shipmentId":"SHIP-1842-A",
    "occurredAt":"2026-09-18T08:30:00.000Z",
    "type":"delivered",
    "trackingNumber":"TRACK-90817",
    "proofOfDelivery":[{
      "objectKey":"proof/SHIP-1842-A/front-door.jpg",
      "filename":"front-door.jpg",
      "contentType":"image/jpeg",
      "sha256":"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
    }],
    "subscribers":[{
      "subscriberId":"storefront-order-page",
      "role":"customer",
      "endpoint":"https://store.example.com/hooks/shipment",
      "eventTypes":["in_transit","delivered"]
    }]
  }'
```

The expected response is `202` with `{"eventId":"b6424964-76c5-4fd2-a5b8-a49104c5b678","queued":1,"skipped":0}`. The queued payload keeps the order and shipment IDs, tracking state, proof-of-delivery object metadata, and the selected destination together for a worker to deliver.

For a direct script run against the queue, use `npm run demo` with the same environment variables. Set `SHIPMENT_SUBSCRIBER_ENDPOINT` to override the demo subscriber endpoint.

## The storefront decision

`src/shipment_event.ts` is the request contract. A subscriber receives the event when its `eventTypes` includes the incoming type. There is one real gotcha in this workflow: an operations desk must still see an exception even if its ordinary event preferences omit it. `subscribersFor` makes that escalation explicit, while an exception without `reason` and `nextAction` is rejected at the request boundary.

Run the focused decision test with:

```bash
npm test
```

Its input is an address exception with an unsubscribed shopper and an operations desk whose normal preference is `delivered`. The expected result contains only `fulfillment-desk`, proving that the exception is escalated without notifying the shopper through a channel they did not select. `npm run typecheck` checks the route and queue payload types as a separate local verification.

## Move from SQS and SNS

Treat the HTTP route as the stable storefront boundary. The migration changes the publisher behind it, not the warehouse or checkout callers.

1. Inventory the SNS shipment topics, SQS consumers, subscriber destinations, and current retry policy.
2. Translate each subscription into the request's `eventTypes`, `role`, and `endpoint` fields.
3. Send shadow events with fresh event IDs and inspect the resulting queue messages without delivering them to shoppers.
4. Compare recipient counts by event type, including a delivered parcel with proof metadata and an address exception.
5. Point one warehouse event source at this route, then expand traffic after its counts match.
6. Keep the prior SNS publisher configuration intact during the observation window; remove it only after the new path is settled.

Rollback is a routing change: point the warehouse source back to the prior publisher and stop traffic to this service. Event IDs remain the reconciliation key, and the former SNS/SQS resources stay in place until the observation window closes.

## Where this example stops

The repository owns validation, recipient selection, and queue publication. A downstream worker owns the final HTTP, email, or SMS delivery and records channel outcomes in the commerce platform. That boundary keeps checkout latency away from subscriber endpoints while leaving delivery policy with the team that owns each channel.

## License

MIT

## Before you deploy: Shipment Subscriber Fanout Fanout Logistics Typescript M

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Shipment Subscriber Fanout Fanout Logistics Typescript M.

**Account & key**

**Shipment Subscriber Fanout Fanout Logistics Typescript M:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Shipment Subscriber Fanout Fanout Logistics Typescript M: Scheduled / background work**
- **Shipment Subscriber Fanout Fanout Logistics Typescript M:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Shipment Subscriber Fanout Fanout Logistics Typescript M:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `queue.publish` is a single HTTPS call inside `src/infrai_queue.ts`, and `npx tsx` is the only tooling involved. For a shipment notification fanout example that is the entire dependency story.
