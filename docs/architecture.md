# Architecture

[Back to README](../README.md)

GimmieClub is one React Native app, one Spring Boot application and one PostgreSQL database. The diagrams are simplified, and leave out details that matter only for security or operations.

## Why one application and one database

Joining a round can fill a seat, use up an invitation, open a group chat, add a line to it and check a club membership. In one database, those changes commit together or not at all. Split across services, each step would need its own way to be undone.

The transaction covers GimmieClub's own records. Live events and push notifications happen after it, and can fail separately.

The tradeoff is that domain boundaries are kept in code, not by a network. Code is grouped by domain, and tests check the rules that cross domains.

## The mobile app

```mermaid
flowchart TB
    gate["App gate<br/>signed out · finishing setup · ready"] --> nav["Navigation<br/>tabs, sheets and pages"]
    nav --> screens["Screens and components"]
    screens --> hooks["Hooks<br/>data and actions"]
    hooks --> cache["Server state cache"]
    cache <--> client["API client<br/>timeouts, error handling"]
    socket["Realtime client<br/>one socket for the signed-in golfer"] --> cache
    push["Push taps"] --> nav
    classDef b fill:#244B3A,stroke:#1F3D2B,color:#F4F1E9
    class gate,nav,screens,hooks,cache,client,socket,push b
```

- **The gate comes before navigation.** Setup is not a screen in the history, so nobody can swipe back into it.
- **The server owns the data.** TanStack Query caches it, and realtime events update or refresh that cache. Drafts and unsent messages are the main exceptions.
- **Sheets are routes.** A round or a request opens over the screen you came from, and a notification can open the same route.
- **State belongs to an account.** It is cleared when the signed-in golfer changes.
- **Tee times use the course's clock.** 8:10 in California reads 8:10 on a phone in Montréal.

## The backend

```mermaid
flowchart LR
    req["Request"] --> sec["Session check<br/>rate limits, size limits"]
    sec --> ctl["Controllers<br/>validation"]
    ctl --> svc["Services<br/>authorization, locks, rules"]
    svc --> db[("PostgreSQL")]
    svc -->|"after commit"| ev["Realtime events"]
    svc -->|"after commit,<br/>separate workers"| ext["Push provider"]
    sweep["Scheduled jobs"] --> svc
    classDef b fill:#244B3A,stroke:#1F3D2B,color:#F4F1E9
    classDef s fill:#F4F1E9,stroke:#244B3A,color:#1F3D2B
    class req,sec,ctl,svc,ev,sweep b
    class db,ext s
```

- Services decide what a golfer may do. When the answer could change mid-request, they check under the same lock as the change.
- Live events and pushes are sent after the commit, so nobody hears about a change that was rolled back.

## Authorization

```mermaid
flowchart LR
    link["Signed-in golfer<br/>current status and role"] --> az["Authorization<br/>what may they do?"]
    az --> r["Round roles"]
    az --> m["Club memberships"]
    az --> c["Connections and blocks"]
    az --> v["Conversations"]
    classDef b fill:#244B3A,stroke:#1F3D2B,color:#F4F1E9
    class link,az,r,m,c,v b
```

Features work with GimmieClub's own golfer identifier and check permissions against current relationships. The rules are covered in **[Authorization](authorization.md)**.

## Clubs, memberships and courses

```mermaid
erDiagram
    GOLFER ||--o{ CLAIM : sends
    CLAIM }o--|| CLUB : "is for"
    GOLFER ||--o{ MEMBERSHIP : holds
    CLUB ||--o{ MEMBERSHIP : has
    CLUB ||--|{ COURSE : owns
    COURSE ||--o{ ROUND : "is played in"
    GOLFER ||--o{ ROUND : "hosts or joins"
    ROUND ||--o| CHAT : has
```

A membership belongs to the club and covers its courses, with exceptions for restricted ones. One database view works out where a golfer is a member.

## Schema changes

The documented revision has 53 versioned migrations. At start-up, the application checks that the tables and columns it expects exist, and stops if they do not. Tests build the schema from nothing, and upgrade databases that already hold data.

## Shape of the system

The design is a single application instance. Rate limits, live connections and the ranking snapshot are held in its memory, which keeps the system small, and PostgreSQL holds the lasting state of rounds, requests and conversations. After a reconnect the app reads current state over HTTP.
