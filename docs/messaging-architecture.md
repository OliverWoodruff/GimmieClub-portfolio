# Group chat access and ordering

[Back to README](../README.md)

## The problem

Every round has a group chat for its host and confirmed golfers. The roster changes until tee-off, and the chat has to follow it.

## Why a member list is a trap

The natural design gives the chat its own members, added on join and removed on leave. That is a second copy of the roster. Every path that changes a seat must remember to update it, and the one that forgets becomes a privacy bug.

## The approach

**The roster is the access list.** The chat stores messages, read positions and mute settings, but no permission. Each read, page and send asks whether the golfer is in the round now, and so does the choice of who receives an event or push.

| Event | Effect on the server |
|---|---|
| Golfer joins | Access from the commit that adds the seat |
| Golfer leaves or is removed | No access from the commit that removes it |
| Round is cancelled | Read-only |
| Seven days after the tee time | Read-only |

**Access is enforced on the server.** When someone leaves, the server also tells their app to drop the chat from memory.

## Sending while someone leaves

```mermaid
sequenceDiagram
    participant A as Sender's request
    participant DB as PostgreSQL
    participant B as Golfer leaving
    A->>DB: lock the chat
    B->>DB: remove seat, wait for the chat lock
    A->>DB: read roster, save message, commit
    B->>DB: post "left the round", commit
    Note over A,B: The message sits before the departure line.<br/>Had the leave committed first, it would not reach them.
```

Messages are numbered under the chat lock, and history is read by number instead of by clock, because clocks can step back.

## Saved is not the same as delivered

| Stage | What can be relied on |
|---|---|
| **Saved** | Once the server answers, the message is committed in PostgreSQL |
| **Live event** | Sent after the commit to open connections on that server. Missed by anyone offline |
| **Push** | Handed to a provider from a bounded queue. Can be late, dropped or turned off |

So the live connection is a hint, and the database is the record.

**After a gap, the app reads again.** The server does not replay missed events. When the connection reopens or the app returns to the foreground, the app fetches current state over HTTP. Reconnecting waits 1, 2, 4, 8 and then 15 seconds, with some randomness so phones do not all return together.

## Keeping a slow provider away from the database

Sending a push on the request's own thread would hold a database connection for as long as the provider takes to answer, and a slow provider could use up the pool. Push runs on separate workers after the commit. A test holds the provider open and checks that no database connection is in use.

## Tests

PostgreSQL tests race a send against the sender leaving, a cancellation, an account deletion and a block. Others check that golfers joining together create one chat with one "joined" line each, and that repeated sends of one keyed message store it once.

## Tradeoffs

- Checking the roster costs a query on each request. In return, no path has to remember to revoke access.
- Sends in one chat take turns. Rounds are small, so the wait is short.
- Live connections are held in the application's memory, which suits a single instance and avoids a separate message broker.
