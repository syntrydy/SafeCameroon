# Sentinel

A Rust prototype for anonymous incident reports, where a person reviews every community alert.

_The repository is named `SafeCameroon` because Cameroon was the pilot country. The product is called Sentinel._

A witness can report without giving their identity. That also means nobody can assume the report is true. Sentinel keeps the claim, the verified case and the alert apart, and requires a reviewer between them.

## Status

**Hackathon prototype**, built in September 2026 for the OSF/Andela hackathon, Track 3: Safety, Reporting & Protection. I haven't confirmed that a public service is running, and I have no evidence of real-world use. **Don't use it to report an emergency.**

| Area | State at this revision |
|---|---|
| API, worker, reviewer console, citizen app | Implemented |
| Rust tests | 248 unit tests and 208 PostgreSQL tests pass locally |
| Web app tests | 110 pass locally |
| Email and SMS | Real adapters (Resend, Infobip) when configured, otherwise a sandbox |
| Web push | Real adapter |
| WhatsApp | Sandbox only |

I chose the scope and designed the domain. The code was written with substantial help from Claude Code.

## How it works

```mermaid
flowchart LR
  R[Report<br/>anonymous claim] --> X[AI extraction<br/>suggestion only]
  R --> V{Reviewer}
  X -.-> V
  V -->|verifies| C[Case]
  C --> P{Reviewer and<br/>alert policy}
  P -->|approve| A[Alert<br/>for one audience]
  A --> M[Subscription matching]
  M --> D[Delivery attempts]
```

Four types carry the workflow, so that a claim can't pass for a verified fact:

| Type | Meaning |
|---|---|
| `Report` | What someone said, unverified |
| `Case` | The incident a reviewer has examined |
| `Alert` | The part of a case that one audience may see |
| `Delivery` | One attempt to reach one person through one channel |

## Rules the code enforces

- **Automation can't verify a case.** It can start a review and nothing more. See [`case_workflow.rs`](crates/application/src/case_workflow.rs).
- **Automation can't send a community or public alert.** Internal and partner alerts follow different rules. See [`alert_workflow.rs`](crates/application/src/alert_workflow.rs).
- **Each alert policy lists the fields it may show.** See [`alert.rs`](crates/domain/src/alert.rs).
- **An organization can only verify incidents and issue community or public alerts it has been trusted with.** Platform administrators are exempt.
- **A fallback channel waits** until the earlier channel has failed permanently. See [`deliveries.rs`](crates/infrastructure/src/postgres/deliveries.rs).

These rules can't judge the evidence. A reviewer can still approve a false report.

## Stack

Rust, Axum, Tokio, SQLx and PostgreSQL for the API and worker. React for the reviewer console, Preact for the offline-capable citizen app, both in English and French. AI extraction goes through OpenRouter and is optional.

```
crates/domain           types and state transitions
crates/application      use cases and authorization
crates/infrastructure   PostgreSQL, channels, storage, AI provider
apps/api                Axum HTTP API
apps/worker             matching and delivery
apps/console            reviewer console
apps/citizen            public reporting app
migrations              database schema
```

## Try the demo

You need stable Rust and Docker. The demo uses a scratch database and sandbox channels, so it contacts nobody and needs no API key.

```bash
git clone https://github.com/syntrydy/SafeCameroon.git
cd SafeCameroon
docker run -d --rm --name sentinel-db -p 127.0.0.1:55432:5432 \
  -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=sentinel_demo postgres:16

export DATABASE_URL=postgres://postgres:postgres@127.0.0.1:55432/sentinel_demo
cargo run -p safe-cameroon-api --bin migrate
cargo run -p safe-cameroon-api --bin demo
```

It follows a fictional report through review, alert, matching, a failed delivery with its fallback, and the audit trail. Each run adds new rows. The first build takes a few minutes and about 4 GB of disk space.

## Run the services

Copy `.env.example` to `.env` and fill it in. The API and the worker need different variables, which the file explains.

```bash
cargo run -p safe-cameroon-api       # http://localhost:3000/health
cargo run -p safe-cameroon-worker

cd apps/console                      # or apps/citizen
cp .env.example .env
npm ci && npm run dev
```

I checked the demo and the tests on 30 December 2026. I didn't run these four services together, because sign-in needs a Google OAuth client and web push needs a key pair.

## Test it

```bash
cargo fmt --check
cargo clippy --workspace --all-targets
cargo test --workspace

# Database tests. The database name must contain "test".
docker exec sentinel-db createdb -U postgres sentinel_test
TEST_DATABASE_URL=postgres://postgres:postgres@127.0.0.1:55432/sentinel_test \
  cargo test --workspace -- --ignored --test-threads=1

# In apps/console and apps/citizen
npm ci && npm run check && npm test && npm run build && npm run lint
```

[CI](.github/workflows/ci.yml) runs the same checks. They also passed there on [20 September 2026](https://github.com/syntrydy/SafeCameroon/actions/runs/35544476240).

## Known limitations

- Any signed-in reviewer can see every case. Ownership across organizations is not solved.
- Resolving a case doesn't notify the people who received the alert. A reviewer sends the follow-up.
- A provider accepting a message doesn't prove that anyone read it.
- Areas are matched as text, not on a map.
- Each country needs its own deployment and database. Only the brand name and the list of towns are meant to change.

## More detail

- [Implementation notes](IMPLEMENTATION_NOTES.md): API behavior, sign-in, rate limits, attachments and deployment
- [Hackathon submission](HACKATHON_SUBMISSION.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md)
- [Case study](https://mougang.africalineage.com/work/sentinel/) and [what Rust can guarantee about human review](https://mougang.africalineage.com/writing/sentinel-trust-model/)

## Author

Built by [Mougang Thomas Gasmyr](https://github.com/syntrydy), senior software and AI engineer in Douala, Cameroon.

Released under the [MIT License](LICENSE).
