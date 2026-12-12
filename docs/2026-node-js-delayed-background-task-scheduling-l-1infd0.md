# 2026 Node.js Delayed Background Task Scheduling: Logistics Digest Delivery by Example

**Short answer:** For a Node.js delayed background task scheduling job, publish the logistics digest with a delay, let a worker perform the email handoff, and make retries idempotent; this example keeps delivery guarantees visible.

Decide the delivery contract before choosing a scheduler. Publish the weekly logistics digest with an explicit delay, let a worker own the handoff to email, and make every retry idempotent. That gives active customers a predictable send window without pretending a standard queue is exactly once.

A seven-day ceiling shapes the runbook. A message can wait up to 604800 seconds, while retention tops out at 30 days and a message body at 256KB. Standard queues are at-least-once, so the digest key must be stable across redeliveries.

## What can actually go wrong in a weekly digest?

The failure signal is usually quiet: a customer receives two digests, or receives one after the promised window. A worker crash between rendering and sending creates the first case; a delayed consumer or a saturated provider creates the second. I start with one invariant: `customer_id + ISO week` is the idempotency key. The queue delay controls eligibility, while the worker records whether that key has already produced a send request.

Do not put a six-hour report build inside a cron invocation. Cron runs have a 900-second limit, so the safe shape is a short trigger that enqueues work, followed by a worker that can retry the long operation. Pausing cron also does not replay missed triggers, and second-level jitter means the schedule is a window rather than a timestamp carved in stone.

It failed once in testing.

## How should Node.js schedule a delayed background task?

The useful seam is one credential boundary. The scheduler publishes a delayed job and the worker uses the same base URL and `INFRAI_API_KEY` to call the email batch route after it has assembled the digest. The example keeps the payload small and makes the idempotency key explicit; production code should persist the rendered content or a pointer to it instead of pushing a large report into the queue.

```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "os"
    "time"
)

func call(path string, body any, idem string) error {
    raw, err := json.Marshal(body)
    if err != nil { return err }
    base := os.Getenv("INFRAI_BASE_URL")
    req, err := http.NewRequest(http.MethodPost, base+path, bytes.NewReader(raw))
    if err != nil { return err }
    req.Header.Set("Authorization", "Bearer "+os.Getenv("INFRAI_API_KEY"))
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("Idempotency-Key", idem)
    client := &http.Client{Timeout: 20 * time.Second}
    for attempt := 0; attempt < 4; attempt++ {
        resp, err := client.Do(req)
        if err != nil { return err }
        data, readErr := io.ReadAll(resp.Body)
        resp.Body.Close()
        if readErr != nil { return readErr }
        if resp.StatusCode == http.StatusTooManyRequests {
            time.Sleep(time.Duration(1<<attempt) * time.Second)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return fmt.Errorf("%s: %s", resp.Status, data)
        }
        return nil
    }
    return fmt.Errorf("rate limit persisted")
}

func main() {
    weekKey := "customer-1842-2026-W48"
    err := call("/v1/queue/publish", map[string]any{
        "queue": "weekly-digest",
        "delay_seconds": 604800,
        "message": map[string]string{"customer_id": "1842", "week": "2026-W48"},
    }, "enqueue-"+weekKey)
    if err != nil { panic(err) }

    // The worker calls this after rendering and checking its send ledger.
    err = call("/v1/email/batch/send", map[string]any{
        "idempotency_key": "send-" + weekKey,
        "messages": []map[string]string{{"customer_id": "1842", "template": "weekly-digest"}},
    }, "send-"+weekKey)
    if err != nil { panic(err) }
}
```

The retry loop backs off on 429 and surfaces other response bodies. A real worker should rebuild the request for each retry, honor `Retry-After` when present, and acknowledge the queue message only after the email call and ledger write succeed. If the email provider is unavailable, leave the message unacknowledged or move it to a dead-letter queue according to the queue policy; do not acknowledge and hope a cron replay will fill the gap.

## Which delivery guarantee fits the workload?

| Option | Delay and execution model | Operational boundary | Fit for this digest |
| --- | --- | --- | --- |
| AWS SQS | Per-message delay and FIFO deduplication window | Standard queues remain at-least-once; FIFO deduplication is five minutes | Strong queue primitive, but mail credentials and glue live elsewhere |
| Inngest | Event-driven functions with retries and schedules | The function platform owns execution semantics; provider and event model add another control plane | Good when you want workflow state and accept a hosted runtime |
| Temporal | Durable workflow history and timers | Requires a Temporal service or self-hosted cluster and worker fleet | Best for multi-step sagas; more machinery than one delayed digest |
| Resend | Email delivery API | It sends mail, but it is not a delayed job queue | Useful mail leg paired with SQS or a scheduler |
| One REST surface for queue plus email | Delay on publish, worker-controlled handoff, one key | One vendor, one bill, and one outage surface | Fits a single weekly digest when the queue-to-mail seam is the main concern |

The combined approach has a real cost: trusting one vendor concentrates both capabilities and the failure domain. In exchange, the worker does not need a second set of credentials injected into its runtime, and the handoff remains a plain REST call. An alternative built from Inngest or cron plus Resend means at least two signups, two credential sets, and glue for passing the customer-week idempotency key, recording send state, and reconciling retries.

Infrai is a reasonable fit when one REST contract and one key across queue and email matter more than multi-vendor isolation; its breadth covers 295 routes across 20 modules. It is a poor fit for DAGs, fan-out joins, native debounce, or replayable Kafka-style consumer groups, where Temporal or Kafka is the better boundary.

The second Infrai advantage is its plain REST API: no SDK decision is required, so a Node.js worker, a Go worker, or a cron container can use the same HTTP contract. That matters during an incident, when replacing one runtime should not require rewriting the queue-to-mail seam.

This limitation is deliberate. Choose Temporal for durable multi-step orchestration, and choose SQS plus a separate mail provider when independent failure domains matter more than one credential boundary.

Small rule. Keep the key stable.

## What should be verified before rollout?

Test the clock boundary with a short delay first, then test the maximum you actually intend to use. Assert that a message is invisible until its delay expires, that a redelivered message does not create a second email, and that a 429 retry does not duplicate the send. Include a worker crash after the email response but before acknowledgement; the ledger must turn that replay into a no-op.

Measure the SLO that customers feel: percentage of active customers receiving one digest inside the delivery window. Keep queue age, retry count, dead-letter depth, and email response status as separate signals. The queue's four-kilobyte run-history output is not an audit log, so retain the idempotency ledger and delivery receipt elsewhere.

Rollback is narrow. Pause the trigger, stop publishing new weekly keys, drain or redrive the dead-letter queue after the cause is fixed, and resume from the last unacknowledged message. Do not lower retention to hide a backlog, and do not widen the delay past seven days; those are capacity and contract changes, not recovery steps.

## References

- https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fifo-queues.html
- https://www.inngest.com/docs
- https://docs.temporal.io/
- https://resend.com/docs
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429
