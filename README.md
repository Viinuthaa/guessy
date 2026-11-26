
# Guessy.

A prediction market platform where users create markets, trade virtual points on YES / NO outcomes, and track how market probabilities change with trading activity.

## Preview

![Guessy Preview](./screenshot.png)

## Live Demo

[https://guessy-27ao.vercel.app](https://guessy-27ao.vercel.app)

## Features

- **Prediction Markets** – Browse and create markets around different questions and events.
- **YES / NO Trading** – Take positions on outcomes using virtual points.
- **Dynamic Pricing** – Market probabilities adjust based on trading activity using an exponential pricing model.
- **User Authentication** – Register and log in with securely hashed passwords and JWT authentication.
- **Portfolio & Trade History** – Track available points and view previous trades.
- **Market Resolution** – Resolve markets and distribute virtual payouts to users who predicted correctly.
- **Trader Leaderboard** – Compare trading performance based on resolved markets.

## How It Works

1. Users create an account and receive 1,000 virtual points.
2. They browse available prediction markets and choose a YES or NO position.
3. Each trade updates the market's pricing based on the total trading activity.
4. Users can track their trades and available balance through their profile.
5. Once a market is resolved, users with the correct prediction receive their virtual payout.

## Pricing Model

Guessy uses an exponential pricing model to calculate YES and NO probabilities based on the total amount traded on each side.

The pricing logic is implemented in a separate backend module, keeping market calculations independent of the API routes.

As trading activity changes, the probabilities adjust dynamically while maintaining a combined probability of 100%.

## Tech Stack

**Frontend:** Next.js, React, TypeScript, CSS

**Backend:** Node.js, Express.js

**Database:** PostgreSQL, Prisma ORM

**Authentication:** JWT, bcrypt

## Project Structure

```text
guessy/
│
├── app/
│   ├── auth/
│   ├── market/
│   │   └── [id]/
│   ├── profile/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
│
├── prisma/
│   ├── migrations/
│   └── schema.prisma
│
├── server/
│   ├── index.js
│   └── pricing.js
│
├── public/
├── screenshot.png
├── package.json
├── next.config.ts
├── prisma7.config.ts
└── tsconfig.json
```

## Status

Built and deployed. The application includes a Next.js frontend, Express backend, PostgreSQL database and dynamic market pricing functionality.