# The work queue: names, settings and rules

**For:** `RabbitMqProvisioner` in `api` (api#26, Angela) and the consumers in `envmgr` (sandbox#31, Filip).

Both programs create the same queues in RabbitMQ, and RabbitMQ refuses the second one if any setting differs. This page is the one place those settings are written down. Why there's a queue at all is in [ADR 0002 §6](../adr/0002-learner-driven-scenarios-and-scale-target.md#6-rabbitmq-for-sandbox-start-and-teardown-only-decided), and the messages are in `contracts`' `jobs.proto`.

**Status:** **DECIDED**, approved by Filip on 2026-12-19. The behaviour was checked on RabbitMQ 4.4.2 with `RabbitMQ.Client` 7.3.1.

## 1. The queues

| Queue | Holds | Written by | Read by |
|---|---|---|---|
| `sandbox.provision` | `ProvisionRequest` | `api` | `envmgr`, only while it has room |
| `sandbox.teardown` | `TeardownRequest` | `api` | `envmgr`, always |
| `sandbox.results` | `ProvisionResult` | `envmgr` | `api` |
| `sandbox.provision.dead` | Requests RabbitMQ gave up on | RabbitMQ | `api` |
| `sandbox.teardown.dead` | Requests RabbitMQ gave up on | RabbitMQ | `api` |

Start and teardown have separate queues, so a full `envmgr` that has stopped taking starts still takes teardowns.

Every queue is durable, not exclusive and not auto-deleted, with these arguments:

| Queue | Arguments |
|---|---|
| `sandbox.provision`, `sandbox.teardown` | `x-queue-type: quorum` · `x-delivery-limit: 3` · `x-dead-letter-exchange: ""` · `x-dead-letter-routing-key: <the queue's name>.dead` |
| The other three | `x-queue-type: quorum` |

- **Both programs declare all five** each time they connect, because either can start first. Declaring a queue that already exists with the same settings does nothing.
- **Changing an argument** later means deleting the queue first, on every broker. Locally, `docker compose down -v` does it, and also deletes the database.
- **No exchange of our own.** Messages go to the default exchange (`""`) with the queue's name as the routing key.

## 2. The messages

| Property | Value |
|---|---|
| Body | The Protobuf message, in binary |
| `message_id` | The message's `request_id`, so a message can be traced without decoding it |
| `type` | The full message name, such as `kubernetes_learning.v1.ProvisionRequest` |
| `content_type` | `application/x-protobuf` |
| `persistent` | `true` |

- **A start's `request_id` is the session's ID.** A session asks for one sandbox, so `api` finds the session from a result without storing anything extra.
- **A teardown's `request_id`** is a new UUID.
- **Publish with confirms and `mandatory`,** on both sides. Without `mandatory`, a message to a queue that doesn't exist disappears silently.

## 3. Taking a message

| What happened | What to do |
|---|---|
| Handled | Publish the result if there is one, wait for its confirm, then ack |
| A passing problem, worth another try | `BasicReject` with `requeue: true` |
| Can't be parsed, so it will never work | `BasicReject` with `requeue: false`, which dead-letters it at once |

**Never requeue with `BasicNack`.** Since RabbitMQ 4.3, a `nack` doesn't count towards the delivery limit, so a failing message would go round forever and never dead-letter. A reject counts, and so does a connection that drops before the ack.

With a limit of 3, a message is delivered at most four times: once, then three more. After that it moves to the `.dead` queue with its body and properties unchanged.

A consumer has 30 minutes to ack, RabbitMQ's default, before the message goes back to the queue.

## 4. `envmgr`

- **One start at a time** from `sandbox.provision`, with prefetch 1. It consumes only while it has room, and cancels that consumer after each message, until the message is answered. At `Sandbox__MaxConcurrent` it waits until a sandbox is destroyed.
- **A create that fails** is an answer, not a retry: it publishes `ProvisionResult.failed` and acks.
- **A repeated start** (the same `request_id`) publishes the same result again while that sandbox exists, instead of making a second one.
- **A teardown for a sandbox it doesn't have** is already done, so it acks. This assumes one sandbox host. A second one would need a teardown queue per host.

## 5. `api`

| It reads | It does |
|---|---|
| A sandbox for a waiting session | Stores `sandbox_id` and `sandbox_host`, and starts the session |
| A sandbox for a session that has ended or failed | Publishes a `TeardownRequest` for it |
| The same sandbox again | Nothing |
| A second sandbox for a session that has one | Publishes a `TeardownRequest` for the second one |
| `ProvisionResult.failed` | Marks the session failed, with the error's message |
| A message in `sandbox.provision.dead` | Marks the session failed. If the body can't be parsed, `message_id` is still the session's ID. |
| A message in `sandbox.teardown.dead` | Logs an error. `Sandbox__MaxLifetime` removes the sandbox later. |

**A result must not be lost,** because the session would wait forever. If the database is down, `api` keeps the message unacked and tries again after a pause, rather than rejecting it. RabbitMQ's default limit of 20 deliveries applies to this queue.

## 6. When RabbitMQ is down

- **`RabbitMQ.Client` reconnects after a drop, but not if the first connection fails.** Both programs need their own retry loop for that, with a pause between tries. `envmgr` uses its own loop for every drop, which also covers a channel the broker closed.
- **`api` still starts,** and answers a new session with `UNAVAILABLE` ("try again") until it's connected.
- **`envmgr` still starts,** keeps its sandboxes running and keeps serving gRPC.

## 7. Who may do what

Locally, both use the `kubelab` user from the dev Compose. On `hetzner`, `api` and `envmgr` each have their own user, on vhost `/`, with the same permissions, set up with the Helm chart (platform#58):

| Permission | Pattern |
|---|---|
| Configure | `^sandbox\.` |
| Write | `^(sandbox\..*\|amq\.default)$` |
| Read | `^sandbox\.` |

`amq.default` is RabbitMQ's name for the default exchange in permissions. With these, declaring a queue outside `sandbox.` is refused.
