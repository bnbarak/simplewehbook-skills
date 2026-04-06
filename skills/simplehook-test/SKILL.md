---
name: simplehook-test
description: Testing patterns for the simplehook codebase — unit, integration, and e2e
version: 1.0.0
metadata:
  filePattern:
    - "**/tests/**"
    - "**/*.test.*"
    - "**/server/src/**"
  bashPattern:
    - "cargo test"
    - "node --test"
    - "npm test"
---

# simplehook — Testing Patterns

Three-layer testing strategy. No overlap between layers.

## Prerequisites

```bash
# Start Postgres (port 5434)
docker compose up -d

# Build the Rust server
cd server && cargo build
```

## Layer 1: Unit Tests (Rust)

Test logic in isolation. No database, no HTTP.

```bash
cd server && cargo test
```

**60 tests** covering:
- Agent: cursor logic, params parsing/clamping, glob-to-SQL, event serialization, lock concurrency
- Tunnel: register/unregister, send/receive, timeout, multi-listener
- Proxy: header serialization, response building
- Queue: backoff schedule, max attempts
- Auth: token extraction, session cookies
- DB: ID generation
- Billing: Stripe signature verification

### Adding unit tests

Add `#[cfg(test)]` modules inline in the source file:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_my_function() {
        assert_eq!(my_function(input), expected);
    }

    #[tokio::test]
    async fn test_async_function() {
        let result = my_async_fn().await;
        assert!(result.is_ok());
    }
}
```

## Layer 2: Integration Tests (Node.js)

Test API endpoints against a real database and real server binary.

```bash
cd tests && node --test agent.test.js   # 17 agent pull tests
cd tests && node --test e2e.test.js     # 20 webhook flow tests
```

### Test harness pattern

Every integration test file follows this pattern:

1. Clean DB (`psql DELETE FROM ...`)
2. Spawn server binary as child process (unique port per test file)
3. Wait for `/health` endpoint
4. Register a project → get `apiKey` + `projectId`
5. Run tests
6. Kill server

```javascript
const SERVER_BIN = path.join(__dirname, '../server/target/debug/simplehook-server');
const DB_URL = 'postgres://admin:secret@localhost:5434/simplehook';
const SERVER_PORT = 8402; // unique per test file!

// Spawn server
serverProcess = spawn(SERVER_BIN, [], {
  env: { DATABASE_URL: DB_URL, PORT: String(SERVER_PORT), ... }
});

// Wait for ready
await waitForServer(`http://localhost:${SERVER_PORT}/health`);

// Register project
const res = await fetch(`http://localhost:${SERVER_PORT}/api/register`, {
  method: 'POST', body: { name: 'test' }
});
const { project_id, api_key } = res.json();
```

### Port allocation

| Test file | Port |
|-----------|------|
| e2e.test.js | 8401 |
| agent.test.js | 8402 |
| stress.test.js | 8403 |
| auth.test.js | 8404 |
| billing.test.js | 8405 |
| (new test) | 8406+ |

### Agent pull integration tests (17 tests)

| Test | What it validates |
|------|-------------------|
| pull empty | No events → `{ events: [], remaining: 0 }` |
| pull after webhook | Send webhook → pull → correct event fields |
| cursor advance | Second pull returns nothing |
| pull n | Send 5 → `pull?n=3` → 3 events, remaining >= 2 |
| path filter | Mixed paths → `path=/github/*` → only github events |
| wait | Long-poll returns when webhook arrives |
| wait timeout | Returns empty after ~2s timeout |
| stream (SSE) | SSE connection receives events as they arrive |
| after override | `after=evt_xxx` reads without advancing cursor |
| listener isolation | Two listener_ids have independent cursors |
| auth (no key) | 401 |
| auth (bad key) | 401 |
| status | Queue overview with correct fields |
| wait conflict | Concurrent wait on same listener_id → 409 |
| stream conflict | Stream active → second consumer → 409 |
| per-route status | Multiple routes show in status breakdown |
| rate limit | 200 or 429 (endpoint shares limits) |

### What NOT to re-test

- Glob edge cases — unit tests cover that
- Event serialization details — unit tests cover that
- WebSocket tunnel mechanics — e2e.test.js covers that
- Billing flows — billing.test.js covers that

## Layer 3: Stress Tests

High-concurrency and resilience testing.

```bash
cd tests && node --test stress.test.js
```

8 tests: concurrent webhooks, disconnect/reconnect, rapid-fire, various body sizes, triple replay.

## Running All Tests

```bash
# Unit tests
cd server && cargo test

# Integration tests (requires docker compose up)
cd tests && node --test e2e.test.js
cd tests && node --test agent.test.js

# All integration tests
cd tests && node --test *.test.js
```

## Adding New Tests

1. **Unit test?** → Add `#[test]` in the relevant `src/*.rs` file's `mod tests`
2. **API test?** → Add to existing `tests/agent.test.js` or `tests/e2e.test.js`
3. **New test file?** → Use port 8406+, follow the harness pattern above
4. **Stress test?** → Add to `tests/stress.test.js`
