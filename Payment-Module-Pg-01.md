# Payment Module --- Architecture & Concepts Notes

> Compiled from the discussion after reviewing the uploaded PhonePe
> payment-module files and the follow-up questions. These notes explain
> the architecture and concepts, not every line of code.

## 1. Scope and files reviewed

Files discussed: - `payments.routes.js` - `payments.controller.js` -
`payments.service.js` - `payments.model.js` - `payments.constants.js` -
`payments.validation.js` - `payments.worker.js` - `phonepe.client.js`

**Scope limitation:** The Outbox service and Outbox model were not
included in the reviewed upload set. Therefore, the Outbox sections
explain the pattern and the function responsibilities discussed, but do
not verify the internal Outbox implementation.

## 2. Overall architecture

``` text
Frontend
   |
   v
Route + Validation
   |
   v
Controller
   |
   v
Payment Service
   |
   +------> MongoDB
   +------> PhonePe API
   +------> Redis / Lock / Cache
   +------> Outbox
                 |
                 v
          Dispatcher / Worker
```

  -----------------------------------------------------------------------
  File                                Responsibility
  ----------------------------------- -----------------------------------
  `payments.routes.js`                Maps API endpoints to controller
                                      methods and attaches middleware.

  `payments.validation.js`            Validates incoming request data.

  `payments.controller.js`            Handles HTTP request/response and
                                      calls the service.

  `payments.service.js`               Contains payment business logic and
                                      coordinates database/gateway
                                      operations.

  `payments.model.js`                 Defines MongoDB payment-related
                                      schemas/models.

  `payments.constants.js`             Holds shared statuses, methods, and
                                      configuration constants.

  `phonepe.client.js`                 Communicates with PhonePe.

  `payments.worker.js`                Runs background reconciliation
                                      work.
  -----------------------------------------------------------------------

Remember the responsibility boundaries: - **Route:** Which controller
handles this URL? - **Validation:** Is the incoming data acceptable? -
**Controller:** What happens with this HTTP request/response? -
**Service:** What business operation must happen? - **Model:** How is
data represented and stored? - **Gateway client:** How does the app
communicate with PhonePe? - **Worker:** What work happens in the
background?

## 3. Simplified payment initiation journey

1.  Customer chooses an order and starts payment.
2.  Frontend calls the payment-initiation API.
3.  Route applies validation.
4.  Controller extracts the required request/customer information.
5.  Controller calls the payment service.
6.  Service checks whether the request is a duplicate.
7.  Service coordinates critical work using idempotency/locking
    mechanisms.
8.  Service creates or updates the payment transaction record.
9.  Service calls PhonePe to initiate checkout.
10. Service stores the gateway/session details needed by the
    application.
11. Controller returns the response to the frontend.
12. Frontend uses checkout information to continue payment.

This is the conceptual flow. Confirm the exact ordering from the current
`initiatePayment()` implementation.

### Simplified payment lifecycle

``` text
INITIATED
    |
    v
PENDING / UNKNOWN
    |
    +-----------> COMPLETED
    |
    +-----------> FAILED

COMPLETED (late payment after cancellation/rejection)
    |
    v
REFUND_PENDING
    |
    +-----------> REFUNDED
    |
    +-----------> REFUND_FAILED
```

This is a simplified lifecycle, not the complete state-transition
specification. Actual allowed statuses/transitions are defined by the
module's constants and transition logic.

## 4. Main service functions

The following functions were identified in the payment service. Their
names indicate their responsibilities; exact internal behavior must be
checked in the implementation.

  ------------------------------------------------------------------------
  Function                             Purpose
  ------------------------------------ -----------------------------------
  `resolveTransaction()`               Finds a transaction using its
                                       transaction identifier or merchant
                                       transaction ID.

  `resolveIdempotentInitiation()`      Checks whether an initiation
                                       request is a duplicate/retry of an
                                       earlier request.

  `cacheIdempotentInitiation()`        Caches an initiation response for
                                       idempotent request handling.

  `initiatePayment()`                  Main workflow for initiating
                                       PhonePe checkout.

  `handleWebhook()`                    Processes a callback received from
                                       PhonePe.

  `applyIntermediateWebhookStatus()`   Applies an intermediate status such
                                       as pending/unknown and arranges
                                       later reconciliation.

  `reconcileCompletedTransaction()`    Handles synchronization when a
                                       transaction is confirmed completed.

  `executeLateRefund()`                Handles a payment received after
                                       the related order was
                                       cancelled/rejected, where a refund
                                       is required.

  `syncRefundGatewayStatus()`          Checks/synchronizes refund status
                                       with the gateway.

  `getPaymentStatus()`                 Retrieves current payment/order
                                       status.

  `processRefund()`                    Initiates a refund workflow.

  `generateDriverDoorstepQr()`         Generates a UPI QR for the driver
                                       doorstep/COD-related flow.

  `reconcilePendingTransactions()`     Background recovery/sweep for
                                       pending transactions/refunds and
                                       related Outbox work.
  ------------------------------------------------------------------------

### Supporting helpers

  -----------------------------------------------------------------------
  Helper                              Purpose
  ----------------------------------- -----------------------------------
  `startPaymentDbTransaction()`       Starts the database
                                      transaction/session used by a
                                      business operation.

  `resolveOrderCasMiss()`             Investigates why a conditional
                                      order update did not match.

  `normalizePaymentMethod()`          Converts payment-method values into
                                      a consistent internal format.

  `parseWebhookPayload()`             Converts incoming PhonePe webhook
                                      payload into a usable internal
                                      representation.

  `normalizeIdempotencyKey()`         Validates/normalizes the
                                      idempotency key supplied for a
                                      request.

  `buildInitiationRequestHash()`      Builds a fingerprint of initiation
                                      request data so requests can be
                                      compared.

  `buildIdempotencyCacheKey()`        Creates the Redis cache key used
                                      for idempotency handling.
  -----------------------------------------------------------------------

### Why so many helpers?

A payment operation can involve duplicate-request protection, lock
coordination, transaction handling, gateway communication, error
handling, status validation, retry scheduling, and response caching.

Helpers separate meaningful responsibilities so the main business
function does not become one giant block. But more helpers do not
automatically mean better architecture. A helper is useful when it
isolates a meaningful responsibility or reusable behavior. A tiny
wrapper that adds no clarity may be unnecessary abstraction.

**Do not refactor helpers before understanding what calls them and what
guarantees they provide.**

## 5. Complex terminology glossary

  -----------------------------------------------------------------------
  Term                                Simple meaning
  ----------------------------------- -----------------------------------
  Idempotency                         Repeating the same request should
                                      not create a duplicate business
                                      operation, such as a second payment
                                      initiation.

  Fingerprint / Hash                  A calculated identity representing
                                      request data; helps compare whether
                                      requests are equivalent.

  Redis                               An in-memory data store commonly
                                      used for caching, short-lived data,
                                      and coordination.

  Distributed lock                    Helps prevent multiple application
                                      instances from performing the same
                                      critical operation simultaneously.

  Mutex                               A mechanism that allows only one
                                      operation into a protected critical
                                      section at a time.

  Lock watchdog                       A mechanism that renews a lock
                                      while an operation is still
                                      running, subject to the lock
                                      design.

  CAS (Compare-And-Set)               Update a record only if its current
                                      value still matches an expected
                                      condition.

  FSM (Finite State Machine)          Defines valid states and allowed
                                      transitions between them.

  ACID transaction                    Transaction properties: atomicity,
                                      consistency, isolation, and
                                      durability.

  Replica set                         A group of MongoDB servers
                                      maintaining the same data;
                                      transactions require a supported
                                      deployment such as a replica set or
                                      sharded cluster.

  Webhook                             An HTTP callback sent by an
                                      external system, such as PhonePe,
                                      to your backend.

  S2S                                 Server-to-server communication.

  Reconciliation                      Comparing the gateway's
                                      authoritative status with the
                                      application's stored status and
                                      correcting discrepancies.

  Outbox                              A database-backed record of an
                                      event waiting to be delivered.

  Retry                               Attempting an operation again after
                                      a failure or uncertain result.

  Exponential backoff                 Increasing the wait between
                                      repeated retries.

  Race condition                      A bug caused by operations
                                      interleaving in an unexpected
                                      order.

  Dead-letter event/job               Work that repeatedly failed and is
                                      isolated for later
                                      inspection/recovery.

  Late payment                        Payment succeeds after the related
                                      order has already been cancelled or
                                      rejected.

  Ledger                              A durable record of financial
                                      movements.

  Audit trail                         History of important changes and
                                      actions.

  Adapter pattern                     Isolates an external provider API
                                      behind an internal interface.

  Service layer                       Layer containing business
                                      operations and rules.

  Controller                          Layer handling HTTP input/output
                                      and delegating business work.

  Worker                              Background process performing work
                                      independently of an active frontend
                                      request.
  -----------------------------------------------------------------------

## 6. Event-driven architecture

In event-driven architecture, one part of the application communicates
that something happened by publishing an event. Other parts can react to
it.

``` text
Order Module
    |
    | publishes ORDER_CREATED
    v
Event mechanism
    |
    +------> Inventory Module
    +------> Notification Module
    +------> Analytics Module
```

Examples of events: - `ORDER_CREATED` - `ORDER_CANCELLED` -
`PAYMENT_COMPLETED` - `REFUND_COMPLETED` - `ORDER_SHIPPED`

An event describes something that has already happened. The receiving
module decides what action to take.

### Event-driven architecture vs Outbox

-   **Event-driven architecture:** The broader communication style where
    modules react to events.
-   **Outbox pattern:** A reliability pattern that stores an event in
    the database before attempting delivery.
-   **Dispatcher / Worker:** Reads pending Outbox events and attempts
    delivery.

Outbox is not mandatory for every event. It is useful when losing an
event would cause an important business inconsistency.

  -----------------------------------------------------------------------
  Business event                      Why reliable delivery matters
  ----------------------------------- -----------------------------------
  `ORDER_CREATED` → Inventory         Inventory must reserve/reduce stock
                                      according to the order.

  `ORDER_CANCELLED` → Inventory       Reserved stock may need to be
                                      released.

  `PAYMENT_COMPLETED` → Order         The order must be marked paid.

  `REFUND_COMPLETED` → Order          Order/refund state must be
                                      synchronized.

  `ORDER_SHIPPED` → Notification      Customer should receive a shipment
                                      update.
  -----------------------------------------------------------------------

A simple UI-only update may not need a durable Outbox event. Decide
based on the business consequence of losing the event.

## 7. What is the Outbox pattern?

The Outbox pattern stores an event in a database so it is not lost if
the application crashes before delivery.

### Without Outbox

1.  An order is saved in MongoDB.
2.  Backend tries to notify Inventory.
3.  Server crashes before event delivery.
4.  Order exists, but Inventory never received `ORDER_CREATED`.

The application can end up with inconsistent business state.

### With Outbox

1.  Save the business change.
2.  Save an Outbox event describing that change.
3.  A background dispatcher/worker reads pending events.
4.  It attempts delivery.
5.  After successful delivery, it marks the event processed.
6.  Failed deliveries can be retried according to the retry policy.

``` text
Business operation
       |
       v
Save business data + Outbox event
       |
       v
Database commit
       |
       v
Outbox dispatcher / worker
       |
       +------> Deliver successfully -> Mark processed
       |
       +------> Delivery fails -------> Retry later
```

### Does Outbox itself send events?

No. Outbox is durable storage/record of events waiting for delivery.

-   `recordOutboxEvent()` --- records an event.
-   `dispatchOutboxEvent()` --- attempts to deliver an event.
-   `dispatchPendingOutboxEvents()` --- finds and dispatches pending
    events.

These function names were identified in the payment-service discussion.
Their exact internal implementation depends on the Outbox service/model,
which were not included in the uploaded files.

### Does Outbox track every event?

It tracks the events the application chooses to record in the Outbox. It
does not automatically capture every event in the application.

### Does Outbox resend failed events?

The Outbox record makes retry possible. A dispatcher/worker must
retrieve pending events and retry them. The Outbox collection alone does
not perform delivery.

### Duplicate delivery

Outbox does not automatically guarantee exactly-once delivery. A
dispatcher can deliver an event and crash before marking it processed.
It may then send the event again.

Therefore, consumers should be **idempotent**: processing the same event
twice should not duplicate the business effect.

## 8. Transactional Outbox Pattern

**Transactional Outbox Pattern** means saving the business data change
and its corresponding Outbox event inside the same database transaction.

Example: PhonePe confirms a payment is complete. Backend needs to: 1.
Update the Payment document to `COMPLETED`. 2. Insert a
`PAYMENT_COMPLETED` event into the Outbox collection.

Both operations run in the same MongoDB transaction.

``` js
const session = await mongoose.startSession();

try {
  session.startTransaction();

  // Operation 1: Update payment
  await Payment.updateOne(
    { _id: paymentId },
    { $set: { status: "COMPLETED" } },
    { session }
  );

  // Operation 2: Insert Outbox event
  await Outbox.create(
    [{
      eventType: "PAYMENT_COMPLETED",
      paymentId
    }],
    { session }
  );

  await session.commitTransaction();

} catch (error) {
  await session.abortTransaction();
  throw error;

} finally {
  await session.endSession();
}
```

This is an educational example, not a replacement for the project's
implementation.

### Why same transaction?

Without a shared transaction:

``` text
1. Payment update succeeds.
2. Server crashes.
3. Outbox event was never inserted.
4. Payment is COMPLETED, but the event is missing.
```

With a shared transaction:

``` text
Payment update
       +
Outbox insert
       |
       v
Same MongoDB transaction
       |
       +------> COMMIT: both persist
       |
       +------> ROLLBACK: neither persists
```

**Atomicity means all-or-nothing.** If the transaction commits, both
writes commit. If it aborts, neither write commits.

Important: - One transaction is used. - There are multiple database
operations inside it. - It is not one single database query. - The
transaction makes those operations one atomic unit.

## 9. Atomic query vs atomic transaction

These concepts are related, but not identical.

### Atomic single-document operation

A single MongoDB write operation on one document is atomic.

``` js
await Payment.updateOne(
  { _id: paymentId },
  { $set: { status: "COMPLETED" } }
);
```

This one-document update is atomic: another operation will not see a
half-written document.

A conditional update can combine a check and a write atomically.

### Atomic transaction

A transaction groups multiple database operations into one atomic unit.

``` js
const session = await mongoose.startSession();

try {
  session.startTransaction();

  await Payment.updateOne(
    { _id: paymentId },
    { $set: { status: "COMPLETED" } },
    { session }
  );

  await Order.updateOne(
    { _id: orderId },
    { $set: { paymentStatus: "PAID" } },
    { session }
  );

  await Outbox.create(
    [{
      eventType: "PAYMENT_COMPLETED",
      paymentId,
      orderId
    }],
    { session }
  );

  await session.commitTransaction();

} catch (error) {
  await session.abortTransaction();
  throw error;

} finally {
  await session.endSession();
}
```

### Comparison

  -----------------------------------------------------------------------
  Point                   Atomic single-document  Atomic transaction
                          operation               
  ----------------------- ----------------------- -----------------------
  Scope                   One document write      Multiple
                                                  operations/documents

  Operations              One write operation     One or more operations

  All-or-nothing          For that operation      Across the transaction

  Example                 Conditional stock       Payment update + Order
                          decrement               update + Outbox insert
  -----------------------------------------------------------------------

Atomic single-document operations and transactions are not mutually
exclusive. A transaction can contain multiple atomic single-document
operations and group them into one larger atomic unit.

**Terminology note:** "Atomic query" is commonly used informally. In
MongoDB, it is more precise to say "atomic single-document write
operation."

## 10. Real example: stock check and reservation

Suppose a product has 10 units in stock. A customer wants to reserve 2
units.

A risky approach:

``` js
const product = await Product.findById(productId);

if (product.stock >= 2) {
  product.stock -= 2;
  await product.save();
}
```

Why risky: two customers can read the same stock value before either
saves the update. Both may believe stock is available, causing
overselling.

A safer conditional atomic update:

``` js
const product = await Product.findOneAndUpdate(
  {
    _id: productId,
    stock: { $gte: 2 }
  },
  {
    $inc: { stock: -2 }
  },
  {
    new: true
  }
);
```

What happens: 1. MongoDB checks whether the product has at least 2
units. 2. If the condition matches, MongoDB decrements stock by 2 in the
same atomic operation. 3. If the condition does not match, no document
is updated and the result is `null`.

This combines the stock condition and decrement in one atomic
single-document operation.

### When is a transaction also needed?

If reservation requires multiple document changes, for example: -
Decrement product stock. - Create an inventory reservation record. -
Update an order record. - Insert an Outbox event.

Then a MongoDB transaction may be appropriate to make those database
changes all-or-nothing.

**Remember:** A conditional stock decrement can be one atomic operation.
A multi-document reservation workflow may need a transaction.

## 11. What is a worker?

A worker is a background process. It performs work independently of an
active frontend request.

Functions identified in `payments.worker.js`:

  ---------------------------------------------------------------------------
  Function                                Purpose
  --------------------------------------- -----------------------------------
  `scheduleTransactionReconciliation()`   Schedules an early status check for
                                          a particular payment.

  `runPaymentsReconcileTick()`            Runs one reconciliation cycle.

  `startPaymentsReconciliationWorker()`   Starts the worker.

  `stopPaymentsReconciliationWorker()`    Stops the worker during shutdown.
  ---------------------------------------------------------------------------

The reviewed worker file showed an initial run after approximately 5
seconds and a recurring sweep approximately every 60 seconds.

### Why is a worker needed?

A frontend request should not have to stay open while the backend waits
for a payment gateway to settle a transaction.

Example: 1. Customer starts payment. 2. PhonePe returns a
pending/unknown status. 3. Backend stores the current status and returns
a response. 4. Worker later checks the gateway for the authoritative
status. 5. If payment is completed, backend updates relevant records.

### In-memory timer vs durable schedule

-   `setTimeout()` and `setInterval()` are in-memory timers. They
    disappear when the process stops/restarts.
-   A database field such as `nextReconciliationAt` stores schedule
    metadata durably.
-   After restart, a worker can query the database and rediscover
    transactions due for reconciliation.

The timer itself is not durable. The database record allows the work to
be rediscovered.

## 12. What is reconciliation?

Reconciliation means comparing your application's stored payment/refund
status with the gateway's authoritative status.

Example:

``` text
Your database: PENDING
PhonePe status: COMPLETED
       |
       v
Reconciliation detects mismatch
       |
       v
Update your database and related business records
```

Why it matters: - Webhooks can be delayed. - Webhooks can fail to reach
the server. - Server can crash while processing a callback. - Gateway
may return an intermediate/uncertain status. - Application needs a
recovery mechanism.

Reconciliation is a recovery/checking process; it is not the same as
initiating a payment.

## 13. Understanding `applyIntermediateWebhookStatus()`

This function was discussed based on the latest version shared in the
conversation.

### Purpose

It handles an intermediate webhook status such as `PENDING` or
`UNKNOWN`, updates the local transaction safely, and makes sure later
reconciliation can be scheduled.

### Simplified execution flow

1.  Read merchant transaction identifier and current time.
2.  Start a database transaction when supported by the current flow.
3.  Attempt a conditional transaction update using transaction ID and
    allowed current statuses.
4.  Update status, reconciliation schedule metadata, version, and status
    history.
5.  If the conditional update does not match, fetch the latest
    transaction and classify why:
    -   It may already be in the target status.
    -   Another update may have happened concurrently.
    -   The webhook may be stale/out of order.
    -   The requested transition may violate the state machine.
6.  Read latest order state where needed.
7.  Decide whether reconciliation is required.
8.  If required, create a reconciliation Outbox event with a
    deduplication key.
9.  Commit the database transaction.
10. After commit, attempt to dispatch the Outbox event.
11. If immediate dispatch fails, the pending event should be recoverable
    by the background retry mechanism.

### Important terms in this function

-   **CAS:** Update only if the current record still satisfies the
    expected condition.
-   **Stale/out-of-order webhook:** A callback that arrives after a
    newer state has already been applied.
-   **Reconciliation schedule version:** A version value used to
    distinguish/revise scheduled reconciliation work.
-   **Dedupe key:** A key used to identify duplicate event
    records/dispatch attempts.
-   **Post-commit dispatch:** Attempt delivery after the database
    transaction has committed.

### Review points discussed

These were review points, not all confirmed production failures:

1.  **Standalone/non-transaction mode:** If payment update, Outbox
    insert, and marker update happen as separate writes, they are not
    atomic together.
2.  **Failed version bump:** If a conditional schedule-version increment
    returns no document, continuing with the old version may create an
    event using a version that was not successfully claimed.
3.  **Marker precision:** A timestamp such as
    `reconciliationOutboxRecordedAt` does not by itself prove which
    schedule version or Outbox event was recorded. A version or event ID
    can provide stronger linkage.
4.  **Dedupe uniqueness:** A dedupe key prevents duplicates only if
    storage/dispatch enforces it appropriately, for example with a
    unique database index and duplicate-key handling.
5.  **Retry mechanism:** Failed immediate dispatch is recoverable only
    if a durable dispatcher/worker actually scans and retries pending
    Outbox events.
6.  **Consumer idempotency:** A worker or consumer must safely handle
    duplicate event delivery.
7.  **Transaction setup:** Production code should distinguish an
    unsupported transaction environment from a genuine
    transaction/session failure. It should not silently downgrade
    critical operations to non-atomic writes.
8.  **Session lifecycle:** Commit, abort, and session cleanup errors
    need deliberate handling.
9.  **State machine:** Allowed and disallowed status transitions should
    be defined and tested.
10. **Read consistency:** Reads that must reflect the transaction's view
    should use the appropriate session/transaction context.

Do not treat every review point as a confirmed bug without checking the
complete implementation and deployment configuration.

## 14. Why does the payment module have so many safety mechanisms?

Payments involve external systems and multiple failure points: -
Customer may click Pay more than once. - Frontend may retry after a
timeout. - PhonePe may respond slowly. - Backend may crash after a
gateway request. - Webhook may arrive late or more than once. - Payment
may complete after an order is cancelled. - Refund may remain pending. -
Two backend instances may try to process the same transaction.

These mechanisms solve different problems; they are not interchangeable.

  -----------------------------------------------------------------------
  Mechanism                           Main problem addressed
  ----------------------------------- -----------------------------------
  Idempotency                         Duplicate client requests.

  Distributed lock                    Concurrent execution across
                                      application instances.

  Conditional atomic update / CAS     Concurrent changes to the same
                                      record.

  MongoDB transaction                 All-or-nothing changes across
                                      multiple database operations.

  Outbox                              Losing an important event between
                                      database commit and event delivery.

  Worker                              Running background work without an
                                      active request.

  Reconciliation                      Recovering/checking status against
                                      the gateway.

  Retry/backoff                       Temporary failures during
                                      processing or delivery.

  State machine                       Preventing invalid status
                                      transitions.
  -----------------------------------------------------------------------

## 15. Focused learning plan

The objective is not to memorize 3,000 lines. It is to understand the
business flow, responsibilities, and guarantees.

1.  **Architecture:** Route → Validation → Controller → Service → Model.
2.  **Payment initiation:** Understand `initiatePayment()` and the
    helpers it calls.
3.  **PhonePe integration:** Understand request/response and gateway
    status handling.
4.  **Webhook processing:** Understand `handleWebhook()` and status
    updates.
5.  **Database safety:** Learn transactions, atomic writes, CAS, locks,
    idempotency, and state transitions.
6.  **Outbox:** Understand event recording, dispatch, deduplication, and
    retries.
7.  **Workers/reconciliation:** Understand scheduling, polling, and
    crash recovery.
8.  **Refund lifecycle:** Understand refund initiation and gateway
    status synchronization.
9.  **Status and QR flows:** Understand `getPaymentStatus()` and
    `generateDriverDoorstepQr()`.
10. **Production verification:** Test failure paths and verify actual
    deployment/database guarantees.

### Learning rules

-   Do not add more helpers/features before understanding existing
    behavior.
-   Do not refactor code just because it looks complex.
-   Understand one business journey at a time.
-   For each function, answer:
    1.  Why does this function exist?
    2.  What is its execution flow?
    3.  Which other functions/services does it depend on?
    4.  What confirmed issue or meaningful risk exists?
-   Separate confirmed bugs from risks that need verification and
    optional improvements.
-   Test behavior before and after any change.

## 16. Quick revision

-   **Event-driven architecture:** Modules react to events that describe
    something that happened.
-   **Outbox:** Stores selected events durably before delivery.
-   **Transactional Outbox:** Saves the business update and its Outbox
    event in the same database transaction.
-   **Dispatcher:** Attempts to deliver Outbox events.
-   **Worker:** Runs background work such as reconciliation and retry
    processing.
-   **Reconciliation:** Checks local state against the gateway's
    authoritative state.
-   **Atomic single-document write:** One document operation is
    all-or-nothing.
-   **Atomic transaction:** Multiple database operations are committed
    or aborted as one unit.
-   **CAS:** Update only if the expected current state still matches.
-   **Idempotency:** Repeating the same request/event does not duplicate
    the business effect.
-   **Stock reservation:** A conditional stock decrement can be atomic;
    a multi-document reservation workflow may need a transaction.

### One-line mental model

``` text
Atomic write protects one document operation.
Transaction protects a group of database operations.
Outbox protects important events from being lost before delivery.
Worker performs background processing.
Reconciliation checks/repairs uncertain external payment state.
```

## 17. Source and verification notes

These notes are based on the payment-module file review and explanations
in the conversation. The files discussed included: -
`payments.service.js` - `payments.routes.js` -
`payments.controller.js` - `payments.model.js` -
`payments.constants.js` - `payments.worker.js` -
`payments.validation.js` - `phonepe.client.js`

The Outbox service and Outbox model were not available in the reviewed
upload set. Therefore, the Outbox sections explain the pattern and
discussed function responsibilities, but do not claim to verify the
internal Outbox implementation.

Code snippets are educational examples. Before using them in production,
verify the actual project schemas, field names, session handling, status
constants, indexes, and error-handling conventions.
