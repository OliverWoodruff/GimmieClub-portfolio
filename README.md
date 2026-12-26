<p align="center">
  <img src="assets/branding/hero.png" alt="GimmieClub: golf with the group chat. Find courses, fill your tee time, and play private clubs as a member's guest" width="100%">
</p>

# GimmieClub

**Golf is better together.**

GimmieClub is a social golf platform designed to help golfers connect, organize rounds and discover new places to play.

Whether you're looking for a playing partner near home, travelling somewhere new, hoping to experience a private course or simply trying to fill an empty spot in your foursome, GimmieClub brings golfers together through their shared passion for the game.

Golfers can discover nearby players through open rounds, connect with private club members, organize games with friends and explore courses through community-driven reviews and rankings.

By combining social connections, round organization, course discovery and messaging in one application, GimmieClub makes it easier to meet people, experience new courses and play more golf.

I am its **Founder and Developer**.

[Features](docs/features.md) · [Gallery](docs/gallery.md) · [Architecture](docs/architecture.md) · [Case studies](#engineering-case-studies) · [Testing](docs/testing-and-reliability.md)

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="assets/screenshots/home.png" alt="Home screen with the next round, upcoming rounds and items that need an answer" width="330"><br><sub><b>Home.</b> The next round, what is coming up, and what needs an answer.</sub></td>
<td width="50%" align="center" valign="top"><img src="assets/screenshots/round-host.png" alt="A hosted round with two join requests and a group chat" width="330"><br><sub><b>Hosting a round.</b> Open spots, join requests and the group chat.</sub></td>
</tr>
</table>

<sub>All app images are the real app running in an iPhone 17 Pro simulator. The golfers, courses, clubs, reviews and messages are fictional.</sub>

## Why GimmieClub Exists

Golf is an inherently social sport, yet finding people to play with is often unnecessarily difficult.

Private golf courses are particularly difficult to access without personal connections. Even golfers who travel frequently or have a strong interest in experiencing different courses may have no way to connect with members willing to host them.

Public-course golfers face similar challenges. Finding playing partners in a new city, meeting golfers in your local area or replacing someone who cancels at the last minute often depends on existing friendships, scattered group chats and individual messages.

Even organizing a casual round with friends can involve repeatedly messaging people to find out who's available.

As a competitive golfer who has played and travelled internationally, I wanted to build a platform that makes these connections easier.

GimmieClub brings golfers into one connected community where they can discover playing partners, organize rounds, share opportunities and build relationships both locally and while travelling.

The goal is simple: make it easier for golfers to connect, discover new experiences and spend more time playing the game they love.

| Problem | GimmieClub's solution |
|---|---|
| **Limited access to private courses** | Connect with club members and discover hosted playing opportunities. Hosting is always the member's choice. |
| **Travelling without local golfing connections** | Discover open rounds, and the golfers in them, in new locations. |
| **Finding regular playing partners** | Meet golfers in your local community. |
| **Last-minute cancellations** | Open available spots to other golfers. |
| **Inefficient round organization** | Invite friends and golfers through a centralized round rather than messaging everyone individually. |

## Engineering highlights

| | |
|---|---|
| **App** | React Native, Expo, TypeScript |
| **Backend** | Java 21, Spring Boot, PostgreSQL, WebSocket |
| **Hard parts** | Last-spot races, private club permissions, chat access, safe retries on poor connections |

- **One seat, one golfer.** Joins, approvals and invitations lock the round and check capacity again before adding anyone. PostgreSQL tests race them against cancellations, blocks and suspensions. [Case study](docs/round-concurrency.md)
- **Permission to play is not membership.** A club member who agrees to host opens nothing. The guest gets one seat in one round, after confirming the exact terms they read. [Case study](docs/private-course-access.md)
- **The roster is the chat's access list.** The server checks who is in the round on every request, so there is no second list to fall out of step. [Case study](docs/messaging-architecture.md)
- **Retries that recognize themselves.** Creating a round, Circle or message carries a key. If the reply is lost, sending it again returns the original. [Case study](docs/submission-reliability.md)
- **A slow query, measured and removed from the common path.** With 500,000 generated reviews, every course page spent over 400 ms of database time on rankings. Now a cached snapshot serves it, and only a cold load pays that cost. [Method and conditions](docs/read-performance.md)

## What it does

| Area | Included |
|---|---|
| **Rounds** | Public or friends-only rounds, instant joining or approval, invitations, guests, handicap preferences, estimated cost |
| **People** | Connections, invite links and QR codes, profile visibility, blocking, reporting |
| **Private clubs** | Reviewed memberships, hosting requests, private conversations, terms to confirm, rules for late cancellation |
| **Courses** | Map and list, filters, reviews with separate ratings, community rankings |
| **Messaging** | Direct messages, round group chats, private host threads, Circles for regular groups |
| **Notifications** | One list for requests, invitations and changes, live updates while connected, taps that open the right screen |
| **Golf Passport** | Courses and countries played, want-to-play list, a personal ranking |

GimmieClub coordinates the golfers. Tee times and payments stay with the course or club. The full list is in **[docs/features.md](docs/features.md)**.

## Workflows

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="assets/demos/create-round.gif" alt="Creating a round, posting it and opening the list of friends to invite" width="330"><br><sub><b>Create a round.</b> Set the group and who can join, post, and see which friends to invite. (<a href="assets/demos/create-round.mp4">video</a>)</sub></td>
<td width="50%" align="center" valign="top"><img src="assets/demos/join-round.gif" alt="Joining a round and chatting with the group" width="330"><br><sub><b>Join a round.</b> Take the last spot and say hello. The host's reply arrives over the live connection. (<a href="assets/demos/join-round.mp4">video</a>)</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="assets/demos/private-access.gif" alt="Requesting a private club round and confirming the host's terms" width="330"><br><sub><b>Play a private club.</b> Ask the members, get a host, read the terms, confirm. (<a href="assets/demos/private-access.mp4">video</a>)</sub></td>
<td width="50%" align="center" valign="top"><img src="assets/demos/course-discovery.gif" alt="Exploring the map and opening a course" width="330"><br><sub><b>Discover courses.</b> From the map to a course and its reviews. (<a href="assets/demos/course-discovery.mp4">video</a>)</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="assets/demos/membership-verification.gif" alt="Adding a club and sending proof of membership" width="330"><br><sub><b>Verify a membership.</b> Add a club and send proof for a person to review. (<a href="assets/demos/membership-verification.mp4">video</a>)</sub></td>
<td width="50%" align="center" valign="top"><img src="assets/demos/rank-courses.gif" alt="The Golf Passport and dragging a course to the top of a personal ranking" width="330"><br><sub><b>Passport and rankings.</b> Where you have played, in your own order. (<a href="assets/demos/rank-courses.mp4">video</a>)</sub></td>
</tr>
</table>

More screens are in the **[gallery](docs/gallery.md)**.

## Architecture

One mobile app, one Spring Boot application, one PostgreSQL database. Joining a round can touch a seat, an invitation, the chat and a club membership, and one transaction keeps those records in step.

```mermaid
flowchart TB
    subgraph app["React Native app"]
        direction LR
        screens["Screens<br/>Expo Router"]
        cache["Server state<br/>TanStack Query"]
        socket["Realtime client"]
    end

    subgraph api["Spring Boot application"]
        direction LR
        edge["Edge<br/>session check, rate limits"]
        domain["Domain services<br/>permissions, rules, locks"]
        jobs["Scheduled work<br/>expiry, held rounds, clean-up"]
    end

    db[("PostgreSQL<br/>versioned with Flyway")]
    out["Push provider"]

    screens --> cache
    socket --> cache
    cache -->|"HTTPS / JSON"| edge
    domain -->|"WebSocket events"| socket
    edge --> domain
    domain --> db
    jobs --> domain
    domain -->|"after commit"| out

    classDef brand fill:#244B3A,stroke:#1F3D2B,color:#F4F1E9
    classDef store fill:#F4F1E9,stroke:#244B3A,color:#1F3D2B
    class screens,cache,socket,edge,domain,jobs brand
    class db,out store
    style app fill:none,stroke:#7A9482
    style api fill:none,stroke:#7A9482
```

| Layer | Technology |
|---|---|
| **Mobile** | React Native 0.86, Expo 57, TypeScript, Expo Router, TanStack Query, Reanimated, Gesture Handler, React Native Maps |
| **Backend** | Java 21, Spring Boot 4, Spring Security, Spring Data JPA, Hibernate, WebSocket |
| **Database** | PostgreSQL 17, Flyway |
| **Testing** | JUnit 5, Spring Boot Test, PostgreSQL concurrency tests, Jest, React Native Testing Library |

**Authorization is application code.** The backend decides what a signed-in golfer may see and do from their current rounds, memberships, connections and blocks. The app keeps its state scoped to one account. [How it works](docs/authorization.md)

More diagrams are in **[docs/architecture.md](docs/architecture.md)**.

## Engineering case studies

| Case study | The problem |
|---|---|
| [Filling a round safely](docs/round-concurrency.md) | Two golfers want the last spot while the host is cancelling |
| [Private club access](docs/private-course-access.md) | A guest needs one round at a club, not a way in |
| [When a host can no longer host](docs/held-rounds.md) | A membership ends and people already have a tee time |
| [Authorization](docs/authorization.md) | The answer changes between showing a button and pressing it |
| [Group chat access and ordering](docs/messaging-architecture.md) | A golfer leaves while a message is being sent |
| [Surviving a bad connection](docs/submission-reliability.md) | The request worked, but the reply never arrived |
| [Faster course rankings](docs/read-performance.md) | Every course page recalculated every review |

## Testing and validation

| Suite | Passed | Failed | Skipped |
|---|---|---|---|
| Backend on PostgreSQL 17 | 1,518 | 0 | 1 |
| Backend on H2 | 1,393 | 0 | 126 |
| Mobile app | 2,506 | 0 | 0 |

Executed tests at commit `59e7a21` on 26 December 2026. The two backend rows are one suite run on two databases, so they are not a combined total. The mobile row covers 195 of 196 test files. Scope, skipped tests and the way races are tested are in **[docs/testing-and-reliability.md](docs/testing-and-reliability.md)**.

## My role

I founded GimmieClub and work across all of it: product rules, interface design, the mobile app, the backend and database, and testing.

## Source code

GimmieClub is proprietary and its source code is private. This repository contains documentation, diagrams and images only. I am happy to go through the design in more depth in an interview.

© 2026 Oliver Woodruff. All rights reserved. See [LICENSE](LICENSE).
