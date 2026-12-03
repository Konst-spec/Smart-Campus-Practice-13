# Smart Campus Room Availability Checker

A React and TypeScript demo for checking classroom availability against fictional bookings.

## Setup

Use Node.js 22 and npm. From the repository root, install the locked dependencies and start the development server.

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. To reproduce the duration-limit scenario, set the demo clock to 09:00, select Room 101, and enter a start time of 11:00 and a duration of 121 minutes.

## Verification

```sh
npm test
npm run typecheck
npm run lint
npm run build
```

Vitest covers availability decisions, time boundaries, and preservation of fictional bookings.
