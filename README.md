# Tixly — Ticket Booking System

Tixly is a full-stack ticket booking application built with Next.js, PostgreSQL, Drizzle ORM, Better Auth, Stripe Checkout and Resend.

## Tech Stack

- Next.js 16
- React 19
- TypeScript
- PostgreSQL
- Drizzle ORM
- Better Auth
- Stripe Checkout
- Resend
- Tailwind CSS
- QRCode

## Features

- User registration and authentication
- Event discovery
- Seat selection
- Temporary seat holds
- Stripe payment
- Ticket generation with QR codes
- Email ticket delivery
- Waitlist registration
- Organizer QR check-in
- Ticket validation
- Payment reminder emails

## Prerequisites

- Node.js 20+
- PostgreSQL database
- Stripe account
- Resend account

## Installation

Clone the repository:

git clone <repository-url>
cd <project-folder>

Install dependencies:

pnpm install

Create the environment file:

cp .env.example .env.local

Configure the environment variables.

Run the development server:

pnpm dev

The application will be available at:

(https://v0-tixly-tb.vercel.app/)

## Production Build

pnpm build
pnpm start
