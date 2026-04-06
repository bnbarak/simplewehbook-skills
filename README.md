# simplehook Skills

Claude Code skill for [simplehook](https://simplehook.dev) — stable webhook URLs for localhost and AI agents.

## Installation

```bash
# Add to your Claude Code project
claude skills add bnbarak/simplewehbook-skills
```

## What's Included

### `simplehook` — API reference for humans and AI agents

Teaches Claude Code how to integrate with simplehook:

**For Humans (SDK):**
- One-line SDK integration for Express, Fastify, Hono, Flask, Django, FastAPI
- WebSocket delivery, automatic retries, event replay
- Listener routing — multiple SDKs on the same project

**For AI Agents (Pull API):**
- `GET /api/agent/pull` — instant, long-poll, or SSE stream
- `GET /api/agent/status` — queue health, cursor positions, connected listeners
- Cursor management, path filtering, listener isolation
- Python and Node.js agent loop examples

**Reference:**
- All API endpoints with request/response formats
- Authentication (Bearer token)
- Rate limits, conflict handling, event TTL

## Usage

Once installed, Claude Code automatically loads the skill when you work with simplehook code. Ask things like:

```
> How do I pull webhook events for my AI agent?
> Set up a long-poll for Stripe checkout events
> What's the response format for /api/agent/pull?
> Add simplehook to my Express app
> How do I use listeners to route events?
```

## Links

- [simplehook](https://simplehook.dev)
- [Docs](https://simplehook.dev/docs)
- [Dashboard](https://simplehook.dev/dashboard)
- [Source](https://github.com/bnbarak/antiwebhook)
