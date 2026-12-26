# Testing and reliability

[Back to README](../README.md)

## Results

One revision of the code, run locally on 26 December 2026:

| Suite | Tests | Passed | Failed | Skipped |
|---|---|---|---|---|
| Backend on PostgreSQL 17 | 1,519 | 1,518 | 0 | 1 |
| Backend on H2 | 1,519 | 1,393 | 0 | 126 |
| Mobile app (Jest) | 2,506 | 2,506 | 0 | 0 |

The backend rows are one suite on two databases, so adding them would count most tests twice. On H2 the skipped tests are almost all PostgreSQL-only. The test skipped on PostgreSQL is an optional load test that is run by hand.

These are automated tests. They do not make the app production-certified, and it has not been through a public beta.

## Why two databases

H2 runs in memory and gives quick feedback. PostgreSQL is what the app is built for, and the two differ where it hurts: lock strength, deadlock detection, partial constraints and timestamp precision. The hardest bugs in this project were invisible on H2.

## What is covered

| Kind | Examples |
|---|---|
| **Service and API** | Rules, validation, status codes and permissions for each workflow |
| **Concurrency, PostgreSQL** | Last seat, accept against withdraw, send against leave, approve against suspend, repeated requests |
| **Authorization and privacy** | Blocks, private clubs, anonymous declines, identical answers for hidden and missing items |
| **Authentication** | Token rotation races, reset against sign-in, registration races, sign-in limits |
| **Migrations** | From empty to latest, and upgrades of databases with existing data |
| **Queries** | Limits on the number of statements, so a list cannot quietly query once per row |
| **App** | Screens, hooks, caching, drafts, lost replies, realtime events, accessibility labels |
| **On screen** | Manual passes on iPhone simulators with an empty, a typical and a busy account |

## How concurrency is tested

Starting many threads and hoping is not enough. Where possible, a test holds one transaction at a known point, starts the other, and then releases it, so the bad order happens every time. Looser races run many rounds and check the end state.

A fix counts when its test fails on the old code. That was recorded for a number of the locking, privacy and session fixes.

## Reliability in the design

- **Limits everywhere.** Statement and lock timeouts, request size caps, rate limits, and bounded queues for push and email.
- **Derived state.** Expiry, chat access and read-only status are worked out on read. Scheduled jobs only save and announce them.
- **Clean shutdown.** Queued emails and pushes get a short time to finish.
- **Readiness check.** A separate endpoint confirms the database answers.

## What the tests do not show

- Behaviour under real users and production traffic.
- Long sessions on poor mobile networks, on physical devices.
- Push delivery to a physical phone.
- Android. The code targets it, and the acceptance passes were on iOS.
- Several backend servers running at once.
