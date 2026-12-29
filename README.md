# JB³ DadChefAI — South African Edition

**A family-focused cooking assistant that helps turn available ingredients into meal ideas.**

## Overview

DadChefAI is a React application aimed at South African households. The interface includes fridge, pantry and freezer inventories, photo-based ingredient analysis, recipe suggestions, shopping lists, lunchbox ideas and cooking-mode components. Its AI features depend on configured providers and have not been verified in this documentation review.

## What the source contains

- `App.tsx` — onboarding, kitchen inventories and navigation between inventory, shopping, recipes and lunchboxes.
- `geminiService.ts` — ingredient and recipe AI request logic, with OpenAI-compatible and Gemini configuration paths.
- `components/` — interface components including recipe cards, cooking mode and sidebar.
- `DEPLOY_CPANEL.md` — deployment instructions.

## Run locally

Requires Node.js and npm.

```bash
npm install
```

Create `.env.local` with credentials for the provider you intend to use, as described by the existing application setup:

```dotenv
OPENAI_API_KEY=your_key
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4.1-mini
```

Or configure Gemini using `GEMINI_API_KEY`. Keep real API keys out of version control. **Before public deployment, confirm that API keys remain server-side:** Vite frontend bundles and browser requests can expose secrets when provider credentials are embedded or forwarded from client-side code. Route provider requests through a secured backend or equivalent server-side proxy, and validate the deployed build and network traffic for key exposure.

```bash
npm run dev
npm run build
```

These commands are defined in `package.json`; they have not been executed as part of this review.

## Development resources

- [Original DadChefAI project in Google AI Studio](https://ai.studio/apps/drive/1Al47xagsvhN2GC6U4Vh7VWLQ0vR5A0h-)

## Project status

**Development prototype.** Recipes and ingredient analysis are AI-assisted and should be checked for accuracy, food allergies and dietary requirements.

## Related repository

A [separate private South African DadChefAI edition](https://github.com/JB3Ai/dadchefai_south_african_edition) exists under JB³. This README does not claim that the two repositories automatically synchronise or identify either as canonical.

Part of the [JB³ portfolio](https://github.com/JB3Ai/JB3Ai). OS³ integration is not confirmed.
