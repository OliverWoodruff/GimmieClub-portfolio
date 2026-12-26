# Surviving a bad connection

[Back to README](../README.md)

## The problem

Golf courses have poor reception. A golfer taps **Post round**, the server creates it, and the reply never arrives. The app sees a timeout. Did it work?

If the app says "failed", the golfer tries again and posts a second round. If it says "done", it may be lying.

## Why the obvious approaches fail

- **Disabling the button** stops double taps, not a retry after a timeout.
- **Retrying automatically** is exactly how duplicates are made.
- **Rejecting similar requests** guesses. Two rounds at one course on one morning can both be real.

## The approach

**Creating a round, a Circle or a message carries a key** chosen by the app when the golfer first submits. The server stores it with what it created.

| The server receives | It answers |
|---|---|
| A new key | Creates it |
| The same key, same details | The original, with nothing sent or notified twice |
| The same key, different details | A conflict, so an edited retry never silently becomes a second round |

```mermaid
sequenceDiagram
    participant G as App
    participant S as Server
    G->>S: post round, key K
    S->>S: create round, store K
    S--xG: reply lost
    Note over G: "It may have gone through.<br/>Trying again is safe."
    G->>S: post round, key K
    S-->>G: the original round
```

The app keeps the key until it gets a clear yes or no, even if the golfer edits the form in between.

**Actions with a visible effect need no key.** After an unclear join, leave or accept, the app reads the round back. If the golfer is in it, that is success.

**The wording follows the evidence.** "Couldn't post your round" appears only when the server said no. With no answer, the app says it may have gone through and that trying again is safe.

## Two copies at once

The key is looked up under a lock the write already takes, or protected by a unique index where there is none. If two copies race, one insert fails, its whole transaction rolls back, and one retry finds the winner's row.

This gives one stored result for one key. It is not a promise about the network: a request may still arrive several times.

## Tests

- Eight parallel copies of one request leave one row, for messages, rounds, Circles and planned rounds.
- A retry sent while the first request is still held on a lock creates one round.
- On the app side, tests cover lost replies, timeouts, edited retries and a double tap.

## Tradeoffs

- The key lives as long as the form. If the golfer closes the app after a lost reply and posts again, that is a new round.
- Older or simpler operations rely on a unique constraint instead, such as one review for each golfer and course.
- Being honest about uncertainty makes the text longer than "Something went wrong".
