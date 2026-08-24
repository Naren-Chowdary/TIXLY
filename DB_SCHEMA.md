# Database Schema

## Overview

The system uses PostgreSQL with Drizzle ORM.

## Tables

### user

Stores registered users.

Main fields:
- id
- name
- email
- emailVerified
- image
- createdAt
- updatedAt

### session

Stores authentication sessions.

Main fields:
- id
- userId
- token
- expiresAt
- createdAt
- updatedAt

### account

Stores authentication provider and account information.

### verification

Stores verification tokens and their expiration information.

### events

Stores event information such as:
- id
- slug
- title
- description
- venue
- date/time
- event status

### seats

Stores event seat inventory.

Main fields:
- id
- eventId
- section
- rowLabel
- seatNumber
- priceCents
- status
- holdExpiresAt
- createdAt

Seat status values:
- available
- held
- sold

### bookings

Stores customer booking and payment information.

Main fields:
- id
- confirmationCode
- userId
- eventId
- totalCents
- status
- idempotencyKey
- stripeSessionId
- reminderSentAt
- createdAt

### booking_seats

Associates seats with bookings and stores ticket/QR information.

### waitlist_entries

Stores users waiting for tickets.

Main fields:
- id
- userId
- eventId
- quantity
- status
- createdAt

Typical status values:
- waiting
- notified

### organizer_events

Maps organizers to events and controls organizer access.

## Relationships

user
  |
  +---- session
  |
  +---- account
  |
  +---- bookings
  |
  +---- waitlist_entries

events
  |
  +---- seats
  |
  +---- bookings
  |
  +---- waitlist_entries
  |
  +---- organizer_events

bookings
  |
  +---- booking_seats

The event is the central entity connecting seats, bookings, waitlist entries and organizers.
