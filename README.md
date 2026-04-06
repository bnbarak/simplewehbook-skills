# simplehook Skills

Claude Code skills for [simplehook](https://simplehook.dev) — stable webhook URLs for localhost.

## Installation

```bash
# Add to your Claude Code project
claude skills add bnbarak/simplewehbook-skills
```

## Skills

### `simplehook` — Webhook API reference

Teaches Claude Code how to interact with the simplehook API:

- **For Humans**: SDK integration with Express, Flask, FastAPI, etc.
- **For AI Agents**: Pull API — instant, long-poll, SSE stream
- Queue status, cursor management, listener isolation
- Authentication, rate limits, error handling

### `simplehook-test` — Testing patterns

How to test simplehook integrations:

- Unit tests (Rust `cargo test`)
- Integration tests (Node.js `node --test` against real DB + server)
- E2E tests (CLI/API chain)

## Usage

Once installed, Claude Code automatically loads these skills when you work with simplehook endpoints or code. You can also reference them directly:

```
> How do I pull webhook events for my AI agent?
> What's the response format for /api/agent/pull?
> How do I set up a long-poll for Stripe events?
```

## Links

- [simplehook](https://simplehook.dev)
- [Docs](https://simplehook.dev/docs)
- [GitHub](https://github.com/bnbarak/antiwebhook)
