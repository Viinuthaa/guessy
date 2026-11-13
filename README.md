# Guessy.

A prediction market where users make guesses, trade virtual points, and watch probabilities change.

## Preview

![Guessy Preview](./screenshot.png)

## Live Demo

https://guessy-27ao.vercel.app

## Features

- Create prediction markets
- Trade YES / NO positions
- Dynamic market pricing
- User authentication
- Portfolio & trade history
- Market resolution
- Trader leaderboard

## How It Works

Users can browse prediction markets and sign in to receive virtual points. These points can be used to take YES or NO positions on available markets. As users trade, the market probability changes based on trading activity. When a market is resolved, users who predicted the correct outcome receive their virtual payout.

## Tech Stack

Next.js · React · TypeScript · CSS · Node.js · Express · PostgreSQL · Prisma


## Project Structure

```text
guessy/
│
├── app/
│   ├── auth/
│   │   └── page.tsx
│   ├── market/
│   │   └── [id]/
│   │       └── page.tsx
│   ├── profile/
│   │   └── page.tsx
│   ├── favicon.ico
│   ├── globals.css
│   ├── icon.svg
│   ├── layout.tsx
│   └── page.tsx
│
├── prisma/
│   ├── migrations/
│   │   ├── 20260927191316_init/
│   │   ├── 20260928165345_add_trades/
│   │   ├── 20260928183132_add_users/
│   │   ├── 20261001180106_add_price_history/
│   │   └── migration_lock.toml
│   └── schema.prisma
│
├── public/
│   ├── file.svg
│   ├── globe.svg
│   ├── next.svg
│   ├── vercel.svg
│   └── window.svg
│
├── server/
│   ├── index.js
│   └── pricing.js
│
├── screenshot.png
├── package.json
├── package-lock.json
├── next.config.ts
├── prisma7.config.ts
├── tsconfig.json
├── eslint.config.mjs
├── postcss.config.mjs
└── .gitignore
```

## Status

Built and deployed.