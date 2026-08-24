# API Documentation

## Authentication

### POST /api/auth/[...all]

Handled by Better Auth for user authentication and session management.

## Seat Holds

### POST /api/holds

Creates a temporary hold for selected seats.

Request:
```json
{
  "seatIds": ["A-1", "A-2"]
}
```

Response:
```json
{
  "seatIds": ["A-1", "A-2"],
  "expiresAt": "2026-08-24T08:00:00.000Z"
}
```

Rules:
- User must be authenticated.
- Between 1 and 8 seats can be held.
- Seats must currently be available.
- Hold duration is 10 minutes.

## Waitlist

### POST /api/waitlist

Adds a user to the event waitlist.

Request:
```json
{
  "eventId": "event-id",
  "quantity": 2
}
```

Response:
```json
{
  "entryId": "uuid",
  "status": "waiting"
}
```

### POST /api/waitlist/promote

Promotes the first eligible waiting entry for an event.

Request:
```json
{
  "eventId": "event-id"
}
```

The endpoint requires organizer access to the event.

## Checkout

### POST /api/checkout

Creates a Stripe Checkout session.

Request:
```json
{
  "eventSlug": "event-slug",
  "title": "Example Event",
  "seats": ["A-1", "A-2"],
  "priceCents": 499800
}
```

Response:
```json
{
  "url": "https://checkout.stripe.com/..."
}
```

## Stripe Webhook

### POST /api/webhooks/stripe

Handles Stripe payment events, including successful and expired checkout sessions.

The webhook is responsible for confirming successful payments and creating the final booking.

## Check-in

### POST /api/check-in

Validates a ticket QR token at the venue.

Request:
```json
{
  "qrToken": "ticket-qr-token"
}
```

Successful response:
```json
{
  "ok": true,
  "checkedInAt": "2026-08-24T08:30:00.000Z",
  "confirmationCode": "TX-12345678"
}
```

The system verifies that:
1. The QR token exists.
2. The organizer owns the event.
3. The booking is paid.
4. The ticket has not already been checked in.
