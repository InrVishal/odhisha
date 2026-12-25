# NightShift

NightShift pools idle GPUs from gaming PCs, cyber cafés and college labs into one compute network. Owners run a small agent and earn money overnight. Buyers get a fixed price and a finish time **before** the job runs, and pay ₹0 if we miss the deadline.

**[Live demo →](https://nightshift-ten-iota.vercel.app)**

![NightShift pricing calculator showing a full cost breakdown](docs/screenshot.png)

**Status: prototype, phase 7 of 9 done.** Payments, UPI payouts and GPU EMI are simulated ("demo mode") and will stay that way in this prototype.

## Run it locally

Node 22.12+. No database server or accounts needed for local dev.

```sh
npm install
cp .env.example .env.local     # fill AUTH_SECRET and CRON_SECRET (32+ chars each)
npm run dev                    # http://localhost:3000
```

The local PGlite database in `./.pglite` migrates itself. To log in, enter any email on `/signin` — with `EMAIL_TRANSPORT=console` the magic link prints to the terminal.

## What's interesting here

- **Pricing in integer paise with BigInt maths** (`lib/pricing.ts`), shared byte-for-byte between server and browser, so the quote the buyer sees is the quote they're charged.
- **Per-request CSP nonce** in `proxy.ts`. Partial Prerendering is deliberately off because a nonce-based CSP needs every page rendered per request.
- **Append-only audit log** enforced by Postgres triggers, not application code (migration `0001`).
- **Every environment variable validated with Zod at server boot** (`lib/env.ts`) — the app refuses to start misconfigured rather than failing at request time.
- **All public copy lives in one file** (`content/site.ts`), with `npm run copy:check` enforcing a banned-word list, so the marketing claims can be reviewed in one place.
- CI runs the integration suite against a real `postgres:17` service container, plus CodeQL and Semgrep.

## Layout

| Path | What it is |
| --- | --- |
| `app/(marketing)/` | Public site: home, how it works, owners, builders, pricing, Time-Bank, FAQ |
| `agent/` | Python agent that runs on the GPU owner's machine |
| `content/site.ts` | All public site copy |
| `lib/pricing.ts` | The pricing formula |
| `lib/security/`, `lib/auth/` | Headers, token generation and hashing, Auth.js config, guards |
| `lib/db/`, `drizzle/` | Drizzle schema, driver selection (Neon / node-postgres / PGlite), SQL migrations |
| `tests/` | Vitest unit + integration; Playwright in `tests/e2e/` |

## Docs

- [SECURITY.md](SECURITY.md) — each security control, where it lives, and the test that proves it
- [TESTING.md](TESTING.md) — every suite and the one command that runs it
- [docs/BUILD_BRIEF.md](docs/BUILD_BRIEF.md) — the original brief

## License

[MIT](LICENSE)
