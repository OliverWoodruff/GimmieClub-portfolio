# Surviving a bad connection

[Back to README](../README.md)

## The problem

Reception on a golf course can be poor. A golfer taps **Post round**, the server creates it, and the reply never arrives. The app sees a timeout. Did it work?

If the app says "failed", the golfer posts a second round. If it says "done", it may be wrong.

## Why the obvious approaches fail

- **Disabling the button** stops double taps, not a retry after a timeout.
- **Retrying without a marker** is how duplicates are made.
- **Rejecting similar requests** guesses. Two rounds at one course on one morning can both be real.

## Creating things: a key

Rounds, Circles and messages are created with a random key, chosen by the app. The server saves it on the row it creates, unique for that golfer.

| The server receives | It answers |
|---|---|
| A new key | Creates it |
| The same key, same details | The original, without notifying anyone again |
| The same key, different details | A conflict, so an edited retry never silently becomes a second round |

```mermaid
sequenceDiagram
    participant G as App
    participant S as Server
    G->>S: post round, key K
    S->>S: create round, store K
    S--xG: reply lost
    Note over G: "It may still have gone through.<br/>Try again."
    G->>S: post round, key K
    S-->>G: the original round
```

After an unclear answer the form keeps its key, even if the golfer edits it. Permissions are checked on the repeat too, so a send that is no longer allowed is refused.

If two copies arrive together, a lock or a unique index lets one insert win. The other rolls back, tries once more and finds the winner's row.

## Changing things: look before deciding

Joining, leaving and accepting have no key. They are limited by the data itself: a golfer has one seat in a round, whatever is sent. The missing piece is knowing what happened. After an unclear answer the app reads the round, and if the golfer is in it, reports success.

This does not replace keys. Reading back works when the result is easy to recognize. It cannot tell one new message from another with the same text.

## What a key guarantees

- A request may arrive more than once. For a given key, one row is stored. That is idempotent handling, not exactly-once execution.
- On the server, a key lasts as long as its row.
- The app keeps the key in memory, so it covers retries within one session of the app.
- Other operations rely on constraints, such as one review for each golfer and course.

## Wording

"Couldn't post your round" appears only when the server said no. With no answer, the app says it may have gone through.

## Tests

- Eight parallel copies of one keyed request leave one row, for messages, rounds, Circles and planned rounds.
- A retry sent while the first request is still waiting on a lock creates one round.
- App tests cover lost replies, timeouts, edited retries and double taps.
