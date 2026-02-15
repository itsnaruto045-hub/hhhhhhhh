# Luci AI - Replit Agent Guide

## Overview

Luci AI is a client-side AI companion web application that provides chat and voice call interactions powered by Google's Gemini API. The app features a character named "Luci" — a friendly, empathetic AI girl — with three main views: text chat, voice call, and user profile settings. All data persistence is handled via browser localStorage (no backend server or database). The app is built with React, TypeScript, and Vite, styled with Tailwind CSS (via CDN).

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 19 with TypeScript, using functional components and hooks throughout.
- **Bundler**: Vite 6, configured to serve on port 5000 with `host: '0.0.0.0'` for Replit compatibility.
- **Styling**: Tailwind CSS loaded via CDN (`<script>` tag in `index.html`), plus Font Awesome icons via CDN. Custom CSS animations (float, glow, sakura petals) defined inline in `index.html`.
- **Project structure**: Flat layout with components in a `components/` directory and shared types/constants/db at the root level.

### Key Files
| File | Purpose |
|------|---------|
| `App.tsx` | Root component, manages global state (API key, messages, profile, active view, sidebar) |
| `index.tsx` | React entry point, mounts App to `#root` |
| `types.ts` | TypeScript interfaces and enums (`Message`, `UserProfile`, `AppViews`) |
| `constants.ts` | System instruction prompt for Luci, API key tutorial URL, creator credit, logo URL |
| `db.ts` | localStorage wrapper for persisting API key, messages, and user profile |
| `components/ChatView.tsx` | Text chat interface using Gemini `generateContent` API |
| `components/VoiceCallView.tsx` | Voice call interface using Gemini Live API with Web Audio API for real-time audio streaming |
| `components/ProfileView.tsx` | User profile settings (name, interests, personality) |
| `components/ApiKeyModal.tsx` | Modal for entering Gemini API key on first use |
| `components/Sidebar.tsx` | Navigation sidebar with links to Chat, Voice, and Profile views |

### Data Storage
- **All client-side**: Uses `localStorage` exclusively. No backend, no database, no server-side storage.
- **Keys stored**: `luci_api_key`, `luci_profile`, `luci_messages`
- **The `db.ts` module** provides a clean abstraction over localStorage with typed get/save/clear methods.
- If a server-side database is ever needed, this would require adding a backend. Currently there is none.

### AI Integration
- **Google Gemini API** via `@google/genai` SDK (version ^1.41.0).
- **Chat**: Uses `gemini-3-flash-preview` model with `generateContent` for text responses. The system instruction defines Luci's personality.
- **Voice**: Uses Gemini's Live API with `Modality.AUDIO` for real-time voice conversations. Audio is captured from the microphone, sent as base64-encoded PCM, and responses are decoded and played through Web Audio API.
- **API key**: User-provided, stored in localStorage. If an API error occurs, the key is cleared and the user is prompted to re-enter it.

### State Management
- React `useState` and `useEffect` hooks — no external state management library.
- Messages and profile are synced to localStorage on every change via `useEffect`.

### Build & Deploy
- **Dev**: `npm run dev` → Vite dev server on port 5000
- **Build**: `npm run build` → `tsc && vite build` → outputs to `dist/`
- **TypeScript config**: `tsconfig.json` references `tsconfig.node.json` (for Vite config). Both must exist for the build to succeed.

## External Dependencies

### NPM Packages
| Package | Purpose |
|---------|---------|
| `@google/genai` | Google Gemini AI SDK for chat and live voice |
| `react` / `react-dom` | UI framework |
| `@vitejs/plugin-react` | Vite plugin for React JSX/refresh |
| `typescript` | Type checking |
| `vite` | Build tool and dev server |

### CDN Resources
- **Tailwind CSS**: Loaded via `https://cdn.tailwindcss.com` script tag in `index.html`
- **Font Awesome 6.4.0**: Icons loaded via CDN stylesheet

### External APIs
- **Google Gemini API**: Requires a user-provided API key from [Google AI Studio](https://aistudio.google.com/app/apikey). Used for both text generation and real-time voice streaming.

### Browser APIs Used
- `localStorage` for data persistence
- `Web Audio API` (`AudioContext`, `AudioBufferSourceNode`) for voice call audio playback
- `MediaDevices API` (`getUserMedia`) for microphone access during voice calls