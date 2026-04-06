---
name: simplehook
description: simplehook webhook API — SDK integration for humans and HTTP pull API for AI agents
version: 1.0.0
metadata:
  filePattern:
    - "**/simplehook*"
    - "**/webhook*"
    - "**/hooks/**"
    - "**/agent/pull*"
  bashPattern:
    - "simplehook"
    - "curl.*agent/pull"
    - "curl.*agent/status"
---

# simplehook — Webhook API Reference

simplehook provides stable webhook URLs for localhost. Two access patterns: SDK (WebSocket) for humans, HTTP Pull API for AI agents.

## Authentication

All API requests use Bearer token auth with your project API key:

```
Authorization: Bearer ak_...
```

Get your key from https://simplehook.dev/dashboard (Project section).

---

## For Humans — SDK Integration

Add one line of code. Your app connects via WebSocket and receives webhooks as normal HTTP requests.

### Express (Node.js)

```typescript
import express from "express";
import { listenToWebhooks } from "simplehook";

const app = express();
listenToWebhooks(app, process.env.SIMPLEHOOK_KEY);

app.post("/stripe/events", (req, res) => {
  console.log("Webhook:", req.body);
  res.json({ received: true });
});
```

### Flask (Python)

```python
from flask import Flask, request
from simplehook_flask import listenToWebhooks

app = Flask(__name__)
listenToWebhooks(app, os.environ["SIMPLEHOOK_KEY"])

@app.post("/stripe/events")
def stripe():
    print("Webhook:", request.json)
    return {"received": True}
```

### FastAPI (Python)

```python
from fastapi import FastAPI, Request
from simplehook_fastapi import listenToWebhooks

app = FastAPI()
listenToWebhooks(app, os.environ["SIMPLEHOOK_KEY"])

@app.post("/stripe/events")
async def stripe(request: Request):
    body = await request.json()
    return {"received": True}
```

### With Listener ID (routing)

```typescript
// Route events to a specific SDK instance
listenToWebhooks(app, process.env.SIMPLEHOOK_KEY, "staging");
```

### SDK Packages

| Framework | Package |
|-----------|---------|
| Express | `simplehook` |
| Fastify | `simplehook-fastify` |
| Hono | `simplehook-hono` |
| Flask | `simplehook-flask` |
| Django | `simplehook-django` |
| FastAPI | `simplehook-fastapi` |

---

## For AI Agents — Pull API

AI agents consume webhooks via HTTP. No WebSocket needed.

### `GET /api/agent/pull`

Pull the next events you haven't seen. Server tracks your cursor automatically.

**Query Parameters:**

| Param | Default | Description |
|-------|---------|-------------|
| `n` | `1` | Number of events to return (1-100) |
| `path` | — | Filter by path glob (e.g. `/stripe/*`) |
| `listener_id` | `default` | Consumer identity — each has its own cursor |
| `wait` | `false` | Long-poll: hold until an event arrives |
| `stream` | `false` | SSE: keep connection open, push events |
| `timeout` | `30` | Seconds to wait (for wait/stream modes) |
| `after` | — | Override cursor: read from this event ID (doesn't advance cursor) |

**Three Modes:**

```bash
# 1. Instant — get what's there now
curl -H "Authorization: Bearer $SIMPLEHOOK_KEY" \
  "https://hook.simplehook.dev/api/agent/pull?n=5"

# 2. Long-poll — block until event arrives or timeout
curl -H "Authorization: Bearer $SIMPLEHOOK_KEY" \
  "https://hook.simplehook.dev/api/agent/pull?wait=true&path=/stripe/*&timeout=60"

# 3. SSE stream — events pushed as they arrive
curl -N -H "Authorization: Bearer $SIMPLEHOOK_KEY" \
  "https://hook.simplehook.dev/api/agent/pull?stream=true&timeout=300"
```

**Response (instant / long-poll):**

```json
{
  "events": [
    {
      "id": "evt_abc123",
      "path": "/stripe/webhook",
      "method": "POST",
      "headers": { "stripe-signature": "t=1712..." },
      "body": "{ \"type\": \"checkout.session.completed\" }",
      "status": "delivered",
      "received_at": "2026-04-06T14:02:31Z"
    }
  ],
  "cursor": "evt_abc123",
  "remaining": 7
}
```

**Response (SSE stream):**

```
event: webhook
data: {"id":"evt_abc123","path":"/stripe/webhook","method":"POST",...}

event: heartbeat
data: {}
```

### `GET /api/agent/status`

Queue health and consumer state.

```bash
curl -H "Authorization: Bearer $SIMPLEHOOK_KEY" \
  "https://hook.simplehook.dev/api/agent/status"
```

**Response:**

```json
{
  "project_id": "p_abc123",
  "queue": {
    "pending": 12,
    "failed": 3,
    "delivered_last_hour": 847,
    "oldest_pending": "2026-04-06T10:23:00Z"
  },
  "listeners": {
    "connected": ["default", "staging"],
    "disconnected": ["ci-agent"]
  },
  "cursors": {
    "default": { "last_event": "evt_043", "behind": 7 }
  },
  "routes": [
    { "path": "/stripe/", "mode": "queue", "pending": 8 }
  ]
}
```

---

## Python Example — Agent Loop

```python
import requests, json, os

KEY = os.environ["SIMPLEHOOK_KEY"]
BASE = "https://hook.simplehook.dev"

while True:
    resp = requests.get(
        f"{BASE}/api/agent/pull",
        headers={"Authorization": f"Bearer {KEY}"},
        params={"wait": "true", "path": "/stripe/*", "timeout": 30}
    )
    data = resp.json()
    for event in data["events"]:
        body = json.loads(event["body"])
        print(f"Stripe: {body['type']}")
        handle_event(body)
```

## Node.js Example — Reactive Agent

```javascript
async function waitForPayment() {
  const res = await fetch(
    "https://hook.simplehook.dev/api/agent/pull?wait=true&path=/stripe/*&timeout=60",
    { headers: { Authorization: `Bearer ${process.env.SIMPLEHOOK_KEY}` } }
  );
  const { events } = await res.json();
  if (events.length > 0) {
    return JSON.parse(events[0].body);
  }
  return null;
}
```

---

## Important Rules

- **One consumer per listener_id** for wait/stream modes. Second concurrent consumer gets `409 Conflict`. Instant pulls are always allowed.
- **Cursor advances on pull.** Use `after=evt_xxx` to re-read without advancing.
- **Rate limit:** 500 requests/min per project (shared with webhook ingestion).
- **Best-effort delivery.** Webhooks may be lost, delayed, or duplicated. Implement idempotency.
- **Events auto-expire** after 30 days.

## Other API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/register` | Create project, get API key |
| `GET` | `/api/events` | List events (filter: `?status=`, `?path=`) |
| `GET` | `/api/events/:id` | Event detail |
| `POST` | `/api/events/:id/replay` | Replay an event |
| `GET` | `/api/routes` | List route configs |
| `POST` | `/api/routes` | Create route (passthrough/queue) |
| `GET` | `/api/listeners` | List listeners |
| `POST` | `/api/listeners` | Create listener |
| `POST` | `/hooks/:project_id/*` | Webhook receiver (3rd parties POST here) |

## Links

- Docs: https://simplehook.dev/docs
- Dashboard: https://simplehook.dev/dashboard
- GitHub: https://github.com/bnbarak/antiwebhook
