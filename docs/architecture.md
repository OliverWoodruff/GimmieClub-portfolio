# Architecture

[Back to README](../README.md)

GimmieClub is one React Native app, one Spring Boot application and one PostgreSQL database. The diagrams are simplified, and leave out details that matter only for security or operations.

## Why one application and one database

Joining a round can fill a seat, use up an invitation, open a group chat, add a line to it and check a club membership. Either all of it happens or none of it does. In one database that is a transaction. Split across services, it would need compensation logic for every step.

The cost is that boundaries depend on discipline. Code is grouped by domain, each rule lives in one service, and tests check the rules that cross domains.

## The mobile app

```mermaid
flowchart TB
    gate["App gate<br/>signed out · finishing setup · ready"] --> nav["Navigation<br/>tabs, sheets and pages"]
    nav --> screens["Screens and components"]
    screens --> hooks["Hooks<br/>one per workflow"]
    hooks --> cache["Server state cache"]
    cache <--> client["API client<br/>timeouts, token refresh"]
    socket["Realtime client<br/>one socket per session"] --> cache
    push["Push taps"] --> nav
    classDef b fill:#244B3A,stroke:#1F3D2B,color:#F4F1E9
    class gate,nav,screens,hooks,cache,client,socket,push b
```

- **The gate comes before navigation.** Setup is not a screen in the history, so nobody can swipe back into it, and Home never flashes before the account is known.
- **The server owns the data.** TanStack Query caches it, and realtime events update that cache. Drafts and unsent messages are the main exceptions.
- **Sheets are routes.** A round or a request opens over the screen you came from, and a notification can open the same route directly.
- **Changing account clears everything.** Cached data, the socket, drafts and unsent messages go before the next account is shown.
- **Tee times use the course's clock.** 8:10 in California reads 8:10 on a phone in Montréal.

## The backend

```mermaid
flowchart LR
    req["Request"] --> sec["Authentication<br/>rate limits, size limits"]
    sec --> ctl["Controllers<br/>validation"]
    ctl --> svc["Services<br/>authorization, locks, rules"]
    svc --> db[("PostgreSQL")]
    svc -->|"after commit"| ev["Realtime events"]
    svc -->|"after commit,<br/>separate workers"| ext["Push · email"]
    sweep["Scheduled sweeps"] --> svc
    classDef b fill:#244B3A,stroke:#1F3D2B,color:#F4F1E9
    classDef s fill:#F4F1E9,stroke:#244B3A,color:#1F3D2B
    class req,sec,ctl,svc,ev,sweep b
    class db,ext s
```

- Authorization runs inside the service, under the same lock as the change. It is not left to the screen that hid a button.
- Something you may not see gives the same answer as something that does not exist.
- Nothing is announced before the transaction that caused it has committed.

## Authentication

```mermaid
flowchart LR
    pw["Email and password"] --> id["Resolve who this is"]
    ext["External identity<br/>(framework only)"] -.-> id
    id --> gate["Account checks<br/>verified, active"]
    gate --> ses["Issue session"]
    ses --> at["Short-lived access token"]
    ses --> rt["Refresh token,<br/>replaced on every use"]
    classDef b fill:#244B3A,stroke:#1F3D2B,color:#F4F1E9
    class pw,ext,id,gate,ses,at,rt b
```

Proving who you are is separate from issuing a session, so another sign-in method can be added without touching the rest. Only email and password is live.

- Reusing a refresh token that was already replaced is treated as theft, and ends the golfer's sessions.
- Registration and password reset give the same answer whether or not an address has an account.
- Closing an account, suspending it or resetting its password also closes its live connections.

## Clubs, memberships and courses

```mermaid
erDiagram
    GOLFER ||--o{ CLAIM : sends
    CLAIM }o--|| CLUB : "is for"
    GOLFER ||--o{ MEMBERSHIP : holds
    CLUB ||--o{ MEMBERSHIP : has
    CLUB ||--|{ COURSE : owns
    COURSE ||--o{ ROUND : hosts
    GOLFER ||--o{ ROUND : "hosts or joins"
    ROUND ||--o| CHAT : has
```

A membership belongs to the club and covers its courses, with exceptions for restricted ones. "Is this golfer a member here?" is answered by one database view, so no check can forget an exception.

## Schema changes

The schema is defined by 53 versioned migrations at the documented revision. The application refuses to start if its model and the schema disagree. Certification tests build the schema from nothing, and upgrade databases that already hold data, including rows that broke rules added later.

## Current limits

- Rate limits and the ranking cache live in each server's memory, so several servers would each keep their own.
- The realtime channel has no replay. The app reads state again after reconnecting.
- GimmieClub has not run under production traffic. The design is tested, not proven by use.
