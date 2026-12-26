# Testing and reliability

[Back to README](../README.md)

## Results

Executed tests at commit `59e7a21`, run from clean copies on one development machine on 26 December 2026:

| Suite | Total | Passed | Failed | Skipped |
|---|---:|---:|---:|---:|
| Backend on PostgreSQL 17 | 1,519 | 1,518 | 0 | 1 |
| Backend on H2 | 1,519 | 1,393 | 0 | 126 |
| Mobile app (Jest) | 2,506 | 2,506 | 0 | 0 |

- **The backend rows are one suite on two databases.** Adding them would count most tests twice.
- **H2 skips 126.** 125 of them need PostgreSQL, and one is an opt-in load test.
- **PostgreSQL skips one,** the same load test. It creates a large data set and is run by hand.
- **The mobile row counts executed tests,** from 195 of 196 test files.
- **The backend suite covers the whole application,** including account and session handling.

## Why two databases

H2 runs in memory and needs no setup. PostgreSQL is what the app is built for, and the two differ where it matters most here. H2 has no shared row lock and no `FOR NO KEY UPDATE`, so both become a plain exclusive lock. Lock interactions such as a message racing a block can only be tested on PostgreSQL.

## What is covered

| Kind | Examples |
|---|---|
| **Service and API** | Rules, validation and permissions for each workflow |
| **Concurrency, PostgreSQL** | Last seat, accept against withdraw, send against leave, approve against suspend, repeated requests |
| **Authorization and privacy** | Blocks, private clubs, anonymous declines, outsiders on chats and requests |
| **Migrations** | From empty to latest, and upgrades of databases with existing data |
| **Queries** | Limits on the number of statements for important lists |
| **App** | Screens, hooks, caching, drafts, lost replies, realtime events, account changes |
| **On screen** | Manual passes on iPhone simulators with an empty, a typical and a busy account |

## How concurrency is tested

Starting many threads and hoping is not enough. Where possible, a test holds one transaction at a known point, starts the other, and then releases it, so the risky order happens on purpose. Looser races run repeatedly and check the end state.

For a number of the locking and privacy rules, the test was also shown to fail without the protection it covers.

## Built-in limits

- Production settings include time limits for statements and lock waits. Requests have size and rate limits, and push has a bounded queue.
- Expiry of requests and read-only chats are worked out when read, so they do not depend on a job. Held rounds use a scheduled job, described in [the case study](held-rounds.md).
- A readiness check confirms that the database answers.

## Scope

These results come from automated tests and simulator passes in a development environment. The concurrency tests cover the interleavings identified as risky, on one application instance.
