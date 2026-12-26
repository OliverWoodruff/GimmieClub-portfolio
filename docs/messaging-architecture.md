# Group chat access and ordering

[Back to README](../README.md)

## The problem

Every round has a group chat for its host and confirmed golfers. The roster changes until tee-off, and the chat has to follow it exactly. Someone who left should not read what is said next, and someone who just joined should be able to.

## Why a member list is a trap

The natural design gives the chat its own members, added on join and removed on leave. That is a second copy of the roster. Each path that changes a seat must remember to update it: leave, host removal, cancellation, account deletion, club revocation. The one that forgets becomes a privacy bug nobody notices.

## The approach

**The roster is the access list.** The chat stores messages, read positions and mute settings, but no permission. Every read, page, send and push asks whether the golfer is in the round now.

| Event | What it takes to change access |
|---|---|
| Golfer joins | Nothing. The seat is the permission |
| Golfer leaves or is removed | Nothing. The seat is gone in the same transaction |
| Round is cancelled | The chat becomes read-only, worked out from the round |
| Tee time passes | Read-only after seven days, worked out from the round |

Anyone without access gets the same answer as for a chat that does not exist.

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
    Note over A,B: The message sits before the departure line.<br/>Had the leave won, the departed golfer could no longer send.
```

Sends and roster changes take the same chat lock, so there is one order of events and everyone sees it. Messages are numbered under that lock, and history is read by number rather than by clock, because two servers' clocks can disagree.

## Live updates

- One WebSocket per signed-in session carries messages, notifications and request changes. The access token travels in a header, not in the URL.
- Events are published after the transaction commits, so nobody is told about a message that was rolled back.
- **The socket is a hint, not the record.** The server does not replay missed events. When the app reconnects or returns to the foreground, it reads the current state again over HTTP.
- Push notifications go out on a separate, bounded worker pool. A slow provider once could have held database connections and stalled the API. A test now keeps the provider hanging and checks that no connection is in use.
- A round chat push never previews the message or names a private club, because it appears on a lock screen.

## Tests

PostgreSQL tests race a send against the sender leaving, a cancellation, an account deletion and a block. Others check that golfers joining together create one chat with one "joined" line each, and that repeated sends store one message.

## Tradeoffs

- Checking the roster on every request costs a query. In return, no path can forget to revoke access.
- One chat's sends take turns. Rounds are small, so the wait is short.
- Without replay, an event can be missed until the next resync. Long periods on poor networks have not been soak-tested on physical devices. That is open work before a release.
