# Smart Transcription

## Overview

Speech-to-text, text-to-speech, and speech-to-speech translation app with Beam Search algorithm. Supports English and Tamil only. Black and blue UI theme.

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite (`artifacts/speech-app`)
- **Backend**: Express 5 (`artifacts/api-server`)
- **STT**: Browser Web Speech API (`SpeechRecognition`)
- **TTS**: Browser Web Speech Synthesis API (`speechSynthesis`)
- **Translation**: Google Translate unofficial API (free, no key, proper Tamil Unicode support)
- **Beam Search**: Real alternative translations from Google Translate `dt=at` parameter
- **Validation**: Zod (`zod/v4`)
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild

## Key Endpoints

- `GET /api/speech/languages` — returns English and Tamil
- `POST /api/speech/translate` — translates text via Google Translate; returns primary translation + up to 5 beam candidates

## Languages

Hardcoded to English (`en-US`) and Tamil (`ta-IN`) only, both in frontend and backend.

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
