# Chapter 26: Payment System

## Core Idea
A payment system moves money correctly (not fast — only ~10 TPS) by combining a double-entry ledger for traceability, idempotency keys for exactly-once charging, async messaging for resilience, and nightly reconciliation against the PSP's settlement file to catch and fix inconsistencies.

## Frameworks Introduced
- **Double-entry ledger**: every money movement writes two balancing entries — one debit, one credit — so the sum of all entries is always zero.
  - When to use: any system tracking monetary value; gives end-to-end traceability.
  - How: for a $1 buyer→seller transfer, debit buyer $1 and credit seller $1; balances must net to zero.
- **Idempotency mechanism (exactly-once = at-least-once + at-most-once)**: retries give at-least-once; an idempotency key gives at-most-once.
  - When to use: any payment API where a client/network may retry.
  - How: client sends an `idempotency-key` (UUID) header; server inserts a row with a unique constraint — on violation it returns the existing result instead of charging again. PSP dedupes on the same nonce.
- **Reconciliation**: nightly compare internal state against the PSP settlement file; classify and fix mismatches.
  - When to use: detect/repair divergence between internal services (ledger vs wallet) and external PSP.
  - How: classifiable+automatable → standard adjustment; classifiable not-automatable → finance team; unclassifiable → manual investigation.

## Key Concepts
- **Pay-in flow**: system receives money from customers on behalf of merchants.
- **Pay-out flow**: system sends money to sellers (often via an accounts-payable provider like Tipalti).
- **PSP (Payment Service Provider)**: moves money between accounts (e.g. Stripe, Braintree); integrated via API or hosted page.
- **Card schemes**: organizations processing card operations (Visa, MasterCard).
- **Hosted payment page**: PSP-provided widget storing card data so you avoid PCI scope — token + redirect URL drive it.
- **Wallet**: tracks each merchant's account balance.
- **Idempotency key**: client UUID (often `payment_order_id`) ensuring an operation applied N times happens once.
- **Retry queue / dead-letter queue**: retryable failures go to the retry queue; terminal failures to the DLQ for inspection.
- **Webhook**: async PSP callback informing the backend of the final payment result.

## Mental Models
- Use **string (not double)** for monetary amounts to avoid floating-point precision loss.
- Use **async (pub/sub, multiple-receiver) communication** when one payment triggers many side effects (ledger, wallet, notifications); use sync only at small scale — sync couples services and propagates failures.
- Default to **exponential back-off** for retries and honor the server's `Retry-After` header.
- Achieve **consistency** by serving reads+writes from the primary (replicas only for failover) or using a consensus DB (CockroachDB/YugabyteDB).

## Anti-patterns
- **Storing raw card data**: triggers heavy PCI compliance; use the PSP hosted page and tokens instead.
- **`double` for money**: precision errors; use string/decimal.
- **No idempotency**: double-click or PSP-succeeded-but-downstream-failed retries double-charge the customer.
- **Synchronous chains everywhere at scale**: long request-response cycles, poor failure isolation, no buffer for traffic spikes.

## Reference Tables

Double-entry ledger ($1 buyer→seller):
| Account | Debit | Credit |
|---|---|---|
| buyer | $1 | |
| seller | | $1 |
(sum of entries = 0)

Retry strategies:
| Strategy | Behavior |
|---|---|
| Immediate | resend at once |
| Fixed interval | wait constant time |
| Incremental | grow interval each retry |
| Exponential back-off | double interval (default choice) |
| Cancel | stop on terminal error / threshold |

`payment_orders` status enum: `NOT_STARTED` → `EXECUTING` → `SUCCESS` / `FAILED`; plus `ledger_updated`, `wallet_updated` booleans.

## Worked Example
Hosted payment page flow:
1. User clicks checkout → client calls payment service with order info.
2. Payment service sends a registration request to the PSP (amount, currency, expiry, UUID for idempotency).
3. PSP returns a token; payment service stores it.
4. User is served the PSP-hosted page (initialized with token + success/failure redirect URL).
5. User enters card details; PSP processes and returns status.
6. User is redirected back: `https://your-company.com/?tokenID=...&payResult=...`.
7. Asynchronously, PSP calls the payment service via webhook with the result.
8. Payment service records the result from the webhook.

Idempotency at the DB: server tries to INSERT the payment row → unique-key constraint violation on retry → server catches it and returns the existing object, so no double charge.

## Key Takeaways
1. Use a double-entry ledger; every movement nets to zero for full traceability.
2. Make payment APIs idempotent via a unique key — exactly-once = at-least-once + at-most-once.
3. Reconcile nightly against the PSP settlement file; route mismatches by classifiability.
4. Never store card data — use PSP hosted pages and tokenization.
5. Prefer async multi-receiver messaging for payment side effects; use retry + dead-letter queues.
6. Represent money as strings; throughput (~10 TPS) is trivial, correctness is everything.

## Connects To
- **Ch27 Digital Wallet**: shares the ledger, exactly-once, and reconciliation goals; wallet deep-dives distributed transactions (2PC/TC-C/saga) and event sourcing for the same correctness needs.
- **Ch24 Object Storage**: same Paxos/Raft-or-consensus-DB approach to strong consistency.
