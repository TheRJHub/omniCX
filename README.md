# omniCX

**An omnichannel customer-experience dashboard for AI-assisted support teams. It shows tickets, customer journeys and AI-agent performance across chat, email and voice.**

## What it is

omniCX is a React single-page dashboard on top of a customer-support backend. In one place, support leads can see what the AI agents resolved on their own, what went to a human, how each channel performs, and the full history of any customer.

| Page | What it shows |
|---|---|
| **Accelr8cx Tickets** | Ticket list with status (open, in progress, AI processing, AI resolved, closed) and lookup by ticket number |
| **Agentic Operations** | AI auto-resolved vs. human-handled volume over the last 7 days, per agent |
| **Channel Performance** | Chat / email / voice volume trends, with a selectable date range |
| **Customer Journey** | One customer's interactions across channels and agents, in time order |
| **Customer 360** | One customer's profile: interactions, tickets, value, satisfaction and risk |
| **Agent Orchestration** | Orchestrator and sub-agent fleet health, and agent performance |

## Screenshot

<!-- Add a screenshot of the dashboard here, e.g. docs/screenshot.png -->
_Screenshot coming soon._

## Tech stack

React 19 · Vite · Material UI (MUI 7) · Recharts · Emotion · ESLint

## Setup

**Prerequisites:** Node.js 20+ and a running omniCX backend API.

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env` file in the project root that points at the backend:
   ```bash
   OMNICX_URL=http://localhost:8000
   ```
   Vite exposes `OMNICX_*` variables to the app (see `envPrefix` in `vite.config.js`).
3. Start the dev server:
   ```bash
   npm run dev
   ```
   Open the URL Vite prints (usually **http://localhost:5173**).

Other scripts: `npm run build` (production build into `dist/`), `npm run preview`, `npm run lint`.

### Backend endpoints used

`GET /tickets`, `GET /tickets/{ticketNo}`, `GET /interactions/history`, `GET /dashboard/agentic-operations`, `GET /dashboard/channel-performance`, `GET /dashboard/agent-orchestration`, `GET /dashboard/sub-agent-fleet`, `GET /dashboard/agent-performance`
