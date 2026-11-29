# Wellness Buddy

> [!NOTE]
> **This is a fork.** The original, [SUMMERxKx/nwHacks](https://github.com/SUMMERxKx/nwHacks), is our team's [nwHacks 2026](https://nwhacks-2026.devpost.com/) submission, so it stays as submitted. This copy only changes the README. The code is the same.

Wellness Buddy is a daily check-in journal with an AI companion. You rate your day and answer a few prompts, and the AI reads your recent check-ins to chat with you and point out patterns, wins and blind spots.

## Features

- **Daily check-in:** rate stress, energy, mood and focus from 1 to 10, and answer prompts such as "What are you proud of today?" and "One intention for tomorrow". You can change the prompts, pick a past date, and keep a streak going.
- **Buddy:** a chat that answers with your last 7 or 30 days of check-ins as context.
- **Patterns:** cards for trends across the last 7 or 30 days, each with what it means, the evidence, an experiment to try, and a confidence level.
- **Wins:** wins and growth notes from the same period.
- **Blind Spots:** habits or patterns you might not notice yourself, with awareness notes.
- **Settings:** a display name and a daily reminder time.
- **Accounts:** email and password sign-up and login. Check-ins are stored per user in Firestore.

## Built with

React · Vite · TypeScript · Tailwind CSS and shadcn/ui · Firebase Authentication and Firestore · OpenRouter

## How the AI is wired

The pages call OpenRouter directly from the browser ([`src/lib/aiService.ts`](src/lib/aiService.ts)), using the key in `VITE_OPENAI_API_KEY`. Vite builds that key into the client, so this setup is for local development only.

The same calls also exist on the server, reading `OPENROUTER_API_KEY` and defaulting to `openai/gpt-4.1-mini`, but the pages don't use them yet:

- [`api/`](api/) as Vercel functions: `buddy-chat`, `generate-patterns`, `generate-wins` and `generate-blind-spots`. Each checks the user's Firebase ID token.
- [`functions/`](functions/) as Firebase Cloud Functions: `buddyChat`, `generatePatterns` and `generateWins`.

## Getting started

1. Install dependencies and start the dev server:

   ```sh
   bun install
   bun run dev
   ```

2. Copy `.env.example` to `.env.local` and fill in your Firebase web app config and an OpenRouter key:

   ```sh
   VITE_FIREBASE_API_KEY=...
   VITE_FIREBASE_AUTH_DOMAIN=...
   VITE_FIREBASE_PROJECT_ID=...
   VITE_FIREBASE_STORAGE_BUCKET=...
   VITE_FIREBASE_MESSAGING_SENDER_ID=...
   VITE_FIREBASE_APP_ID=...
   VITE_FIREBASE_MEASUREMENT_ID=...
   VITE_OPENAI_API_KEY=...   # an OpenRouter key
   ```

Run the tests with `bun run test`.

## Project structure

```
src/
├── pages/        Home (check-in), Buddy, Patterns, Wins, BlindSpots, Login
├── components/   Layout, settings, and shadcn/ui components
└── lib/          Firebase, check-in prompts, and the AI calls
api/              Vercel functions for the AI calls
functions/        Firebase Cloud Functions for the AI calls
```

## Contributors

[Samar Khajuria](https://github.com/SUMMERxKx) and [Muhammad Yasir Khan](https://github.com/YasirKhan36).
