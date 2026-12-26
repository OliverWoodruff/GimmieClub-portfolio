<p align="center">
  <img src="assets/branding/hero.png" alt="GimmieClub: golf with the group chat. Find courses, fill your tee time, and play private clubs as a member's guest" width="100%">
</p>

# GimmieClub

**GimmieClub is a mobile app for organizing golf with other people.** Golfers discover courses, post or join rounds, plan them in a group chat, and ask members of private clubs to host them. I am its founder and developer.

[Features](docs/features.md) · [Gallery](docs/gallery.md) · [Architecture](docs/architecture.md) · [Case studies](#technical-case-studies) · [Testing](docs/testing-and-reliability.md)

| At a glance | |
|---|---|
| **Product** | A social golf app: courses, rounds, private club access and messaging |
| **Status** | In development since August 2026. Feature-rich and running end to end; not yet released |
| **App** | React Native, Expo, TypeScript |
| **Backend** | Java 21, Spring Boot, PostgreSQL, WebSocket |
| **Hard parts** | Last-spot races, private club authorization, group chat access, unreliable mobile networks |
| **Source code** | Private. This repository documents the product and its engineering |

<table>
<tr>
<td width="33%" valign="top"><img src="assets/screenshots/home.png" alt="Home screen with the next round, upcoming rounds and items that need an answer" width="100%"><br><sub><b>Home.</b> The next round, what is coming up, and what needs an answer.</sub></td>
<td width="33%" valign="top"><img src="assets/screenshots/course-map.png" alt="Map of courses around San Diego with played and saved courses marked" width="100%"><br><sub><b>Course map.</b> Courses nearby, with played and saved ones marked.</sub></td>
<td width="33%" valign="top"><img src="assets/screenshots/round-host.png" alt="A hosted round with two join requests" width="100%"><br><sub><b>Hosting.</b> Open spots, join requests and the group chat.</sub></td>
</tr>
</table>

<sub>Every screen in this repository is the real app running in an iPhone 17 Pro simulator. The golfers, courses, clubs, reviews and messages are fictional.</sub>

## Why it exists

A tee time needs people. Golfers fill theirs through group chats, favours and luck, and someone new to an area has nobody to ask. Private clubs are harder still: most allow guests, but only with a member, and there is no simple way to meet one.

GimmieClub gives both a clear path. A round has a host, open spots, a cost and a chat. A private club request goes to verified members who choose to receive them, and one of them may host you.

It is for golfers who want a game, hosts who want a full group, and club members who enjoy having guests on their own terms.

## Key engineering achievements

- **The last spot goes to one golfer.** Every way into a round takes the same locks in the same order, then checks capacity again. Tests race joins, approvals, cancellations and blocks against each other on PostgreSQL.
- **Access that cannot go stale.** A group chat keeps no member list of its own. It reads the round's roster on every request, so leaving a round ends access to its messages in the same transaction.
- **Hosting without handing over the keys.** A member who agrees to host grants no access to the club. The guest gets one seat in one round, and only after confirming its exact terms.
- **Retries that do not duplicate.** Messages, rounds and Circles carry a key that survives a lost reply. The server answers a repeat with the original.
- **Reads measured, then fixed.** With 500,000 reviews in a test database, opening a course spent over 400 ms recalculating rankings. With a cached snapshot it averages about 1 ms.
- **Tested on the real database engine.** The backend suite runs on both H2 and PostgreSQL 17, and the app has more than 2,500 tests of its own. [Exact results](docs/testing-and-reliability.md).

## The app in motion

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="assets/demos/create-round.gif" alt="Creating a round, adding a friend and posting it" width="330"><br><sub><b>Create a round.</b> Pick a time, add a friend, choose who can join, and post. (<a href="assets/demos/create-round.mp4">video</a>)</sub></td>
<td width="50%" align="center" valign="top"><img src="assets/demos/join-round.gif" alt="Joining a round and chatting with the group" width="330"><br><sub><b>Join a round.</b> Find an open spot, join, and say hello. The host's reply arrives live. (<a href="assets/demos/join-round.mp4">video</a>)</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="assets/demos/private-access.gif" alt="Requesting a private club round and confirming the host's terms" width="330"><br><sub><b>Play a private club.</b> Ask the members, get a host, read the terms, confirm. The status changes as the host answers. (<a href="assets/demos/private-access.mp4">video</a>)</sub></td>
<td width="50%" align="center" valign="top"><img src="assets/demos/course-discovery.gif" alt="Exploring the map and opening a course" width="330"><br><sub><b>Discover courses.</b> From the map to a course and its reviews. (<a href="assets/demos/course-discovery.mp4">video</a>)</sub></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="assets/demos/membership-verification.gif" alt="Adding a club and sending proof of membership" width="330"><br><sub><b>Verify a membership.</b> Add a club and send proof for review. (<a href="assets/demos/membership-verification.mp4">video</a>)</sub></td>
<td width="50%" align="center" valign="top"><img src="assets/demos/rank-courses.gif" alt="The Golf Passport and dragging a course to the top of a personal ranking" width="330"><br><sub><b>Passport and rankings.</b> Where you have played, and your own order of favourites. (<a href="assets/demos/rank-courses.mp4">video</a>)</sub></td>
</tr>
</table>

## Private club access

<table>
<tr>
<td width="33%" valign="top"><img src="assets/screenshots/private-club.png" alt="Private club page explaining that guests play with a member" width="100%"><br><sub><b>Ask.</b> The club page says plainly how guests get to play.</sub></td>
<td width="33%" valign="top"><img src="assets/screenshots/request-incoming.png" alt="A member reading a golfer's request to play" width="100%"><br><sub><b>Decide.</b> The member sees who is asking, and why.</sub></td>
<td width="33%" valign="top"><img src="assets/screenshots/request-confirm.png" alt="Round details waiting for the guest to confirm" width="100%"><br><sub><b>Confirm.</b> There is no round until the guest agrees to its terms.</sub></td>
</tr>
</table>

More screens are in the **[gallery](docs/gallery.md)**.

## What the app covers

| Area | Included |
|---|---|
| **Courses** | Map and list, search and filters, reviews with separate ratings, community rankings, played and want-to-play lists |
| **Rounds** | Create, edit, join, request, invite, leave and cancel; guests, capacity, handicap preferences, estimated cost, visibility |
| **Private clubs** | Membership review, request preferences for each club, private conversations, terms to confirm, late-cancellation rules |
| **Messaging** | Direct messages, round group chats, private host threads, and Circles for regular groups |
| **People** | Connections, invite links and QR codes, profile visibility, block, mute and report |
| **Golf Passport** | Courses and countries played, personal rankings by drag and drop |
| **Account and safety** | Email verification, password reset, session revocation, account deletion, moderation and membership review tools |

Details, and what is deliberately not finished yet, are in **[docs/features.md](docs/features.md)**.

## System architecture

One mobile app, one Spring Boot application and one PostgreSQL database. Joining a round can touch the seat, an invitation, the chat and a club membership at once, and a single database transaction keeps them consistent.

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
        edge["Edge<br/>authentication, rate limits"]
        domain["Domain<br/>rounds, clubs, requests, messaging, courses, safety"]
        jobs["Scheduled work<br/>expiry, held rounds, clean-up"]
    end

    db[("PostgreSQL<br/>versioned with Flyway")]
    out["Push and email providers"]

    screens --> cache
    socket --> cache
    cache -->|"HTTPS / JSON"| edge
    domain -->|"WebSocket events"| socket
    edge --> domain
    domain --> db
    jobs --> db
    domain -->|"after commit"| out

    classDef brand fill:#244B3A,stroke:#1F3D2B,color:#F4F1E9
    classDef store fill:#F4F1E9,stroke:#244B3A,color:#1F3D2B
    class screens,cache,socket,edge,domain,jobs brand
    class db,out store
    style app fill:none,stroke:#7A9482
    style api fill:none,stroke:#7A9482
```

More diagrams are in **[docs/architecture.md](docs/architecture.md)**.

## Technical case studies

| Case study | The problem |
|---|---|
| [Filling a round safely](docs/round-concurrency.md) | Two golfers want the last spot while the host is cancelling |
| [Private club access](docs/private-course-access.md) | A guest needs one round at a club, not a way in |
| [When a host can no longer host](docs/held-rounds.md) | A membership ends and people already have a tee time |
| [Group chat access and ordering](docs/messaging-architecture.md) | A golfer leaves while a message is being sent |
| [Surviving a bad connection](docs/submission-reliability.md) | The request worked, but the reply never arrived |
| [Fast reads without stale rankings](docs/read-performance.md) | Every course page recalculated every review |

## Technology stack

| Layer | Technology |
|---|---|
| **Mobile** | React Native 0.86, Expo 57, TypeScript, Expo Router, TanStack Query, Reanimated, Gesture Handler, React Native Maps |
| **Backend** | Java 21, Spring Boot 4, Spring Security, Spring Data JPA, Hibernate, WebSocket |
| **Database** | PostgreSQL 17 for certification, Flyway migrations |
| **Integrations** | Expo push notifications, Resend email, Sentry error reporting |
| **Testing** | JUnit 5, Spring Boot Test, PostgreSQL concurrency tests, Jest, React Native Testing Library |

The integrations are built into the code. The demo in these images runs without any of them.

## Testing

| Suite, one revision, 26 December 2026 | Passed | Failed | Skipped |
|---|---|---|---|
| Backend on PostgreSQL 17 | 1,518 | 0 | 1 |
| Backend on H2 | 1,393 | 0 | 126, almost all PostgreSQL-only |
| Mobile app | 2,506 | 0 | 0 |

The two backend rows are the same suite on two databases, so they should not be added together. What the tests cover, and what they do not, is in **[docs/testing-and-reliability.md](docs/testing-and-reliability.md)**.

## My role

I founded GimmieClub and work on all of it:

- **Product**: the rules for hosting, requesting, confirming and cancelling, and what to leave out.
- **Design**: the app's visual language, flows and wording.
- **Mobile development**: screens, navigation, caching, realtime updates and gestures.
- **Backend development**: data model, authorization, concurrency and migrations.
- **Quality**: test strategy, PostgreSQL certification and simulator acceptance passes.

## Source code availability

GimmieClub is proprietary and its source code is private. This repository contains documentation, diagrams and images only. I am happy to go through the design in more depth in an interview.

© 2026 Oliver Woodruff. All rights reserved. See [LICENSE](LICENSE).
