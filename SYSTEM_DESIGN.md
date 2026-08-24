# System Design

## 1. Seat Hold and TTL Mechanism

The ticket booking system uses temporary seat holds to prevent users from losing their selected seats while completing payment. When a user selects seats, the system verifies that the requested seats are available. The seats are then transitioned from `available` to `held` and assigned a `holdExpiresAt` timestamp.

The hold period is 10 minutes. The expiration timestamp is calculated as:

`holdExpiresAt = current time + 10 minutes`

The TTL prevents abandoned checkout sessions from permanently blocking inventory. A production deployment should periodically identify expired holds and return those seats to the `available` state using a scheduled worker, cron job, or database cleanup process.

The intended lifecycle is:

`AVAILABLE -> HELD -> SOLD`

or, when payment is not completed:

`AVAILABLE -> HELD -> AVAILABLE`

## 2. Concurrency Prevention

Concurrency is important because multiple users may attempt to purchase the same seat at the same time. PostgreSQL should be treated as the source of truth rather than relying only on frontend state.

Seat acquisition should use an atomic conditional update such as:

`UPDATE seats SET status = 'held' WHERE id = ? AND status = 'available'`

The application should verify that the expected number of rows were updated. If fewer rows were updated, another request has already acquired one or more seats and the booking should fail with a conflict response.

For stronger protection, seat acquisition should be performed inside a database transaction with row-level locking where appropriate.

The booking flow also uses an idempotency key. This prevents duplicate bookings when the same request is retried because of network failures or repeated submissions.

## 3. Waitlist Auto-Assignment Flow

When suitable seats are unavailable, users can join the waitlist. Each entry stores the user, event, requested quantity, status and creation timestamp.

The waitlist follows FIFO ordering. When seats become available, the system selects the earliest eligible entry whose status is `waiting`.

The intended flow is:

`WAITING -> NOTIFIED -> OFFERED -> BOOKED`

The selected user receives a time-limited offer for the available tickets. If the user completes payment within the offer period, the booking is confirmed.

If the user does not complete payment before the offer expires, the seats are released and the next eligible waitlist entry is processed.

This provides fair ordering while preventing available tickets from remaining reserved for inactive users.

## 4. Time-Limited Offer Handling

A waitlist offer should contain an explicit expiration timestamp:

`offerExpiresAt = current time + offer duration`

Every payment attempt must verify that the offer has not expired. If the current time is later than `offerExpiresAt`, the payment request should be rejected and the reserved seats released.

Expired offers should also be processed asynchronously so that inventory does not remain blocked when no user request occurs.

The offer lifecycle is:

`OFFERED -> ACCEPTED`

or:

`OFFERED -> EXPIRED`

An accepted offer becomes a normal booking after successful Stripe payment.

## 5. Payment and Ticket Confirmation

Stripe Checkout is used for payment processing. The Stripe webhook is treated as the authoritative source for payment confirmation.

After a verified successful payment webhook, the system creates the booking, associates the purchased seats with the booking, generates unique QR ticket tokens and sends ticket information to the customer.

At venue entry, the organizer submits the QR token to the check-in API. The system verifies the event, payment status and whether the ticket has already been used.

This architecture separates inventory management, payment processing and ticket validation while maintaining PostgreSQL as the authoritative source for seat and booking state.
