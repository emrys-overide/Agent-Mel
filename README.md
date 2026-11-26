# Melch Agent Office (Agent-Mel)

Interactive multi-agent orchestration platform built with **TypeScript**, **React 19**, **Express**, **Vite**, and the live **Google Gemini API** (`@google/genai`).

## Architecture & Capabilities
- **Hierarchical Multi-Agent Control:** Main orchestrator bot capable of spawning specialist agents with scoped access clearance levels, permitted tool sets, and compute budgets.
- **Event & Governance Primitives:** Strongly typed workspace state (`src/types.ts`) covering agent profiles, tool execution events (`ToolEvent`), agent handoffs (`HandoffEvent`), approval cards (`ApprovalCardData`), plugins, skills, and generated artifacts.
- **Full-Stack TypeScript Runtime:** Express API server (`server.ts`) paired with a Vite + React 19 + Tailwind CSS v4 frontend (`src/App.tsx`).

## Project Structure
- `server.ts` — Express server, Vite middleware integration, workspace state management, and Gemini API orchestration
- `src/App.tsx` & `src/components/` — Multi-agent workspace UI, handoff timelines, and approval flows
- `src/data/` — Initial workspace seed state (`initialData.ts`)
- `src/types.ts` — Shared TypeScript interfaces for agents, tools, handoffs, approvals, plugins, and skills

## Local Development
1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env` and configure your environment variables:
   - `GEMINI_API_KEY` — Google Gemini API key
   - `APP_URL` — Application base URL (optional for local dev)
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Type-check or build for production:
   ```bash
   npm run lint
   npm run build
   npm start
   ```