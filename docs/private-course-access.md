# Private club access

[Back to README](../README.md)

## The problem

Most private clubs allow guests who play with a member. A golfer wants to ask, and a member may want to say yes, on their own terms. The system has to connect them without opening the club, exposing its members, or promising a tee time nobody agreed to.

## What the first version got wrong

Accepting a request used to give the golfer access to the club. It was easy to build and wrong in a way that lasts: one yes to one morning became standing access. All members also shared one conversation with the golfer, and accepting ended all contact at the moment the two needed to talk.

I replaced it rather than patching it.

## The approach

**Agreeing to host grants nothing.** The request has its own lifecycle, and no status in it gives access to anything.

```mermaid
stateDiagram-v2
    [*] --> Pending: golfer asks
    Pending --> Arranging: one member agrees to host
    Arranging --> AwaitingConfirmation: host sends the round details
    AwaitingConfirmation --> AwaitingConfirmation: host changes them
    AwaitingConfirmation --> Confirmed: guest confirms that version
    Arranging --> Pending: host steps back, guest reopens
    Pending --> Closed: withdrawn or expired
    Arranging --> Closed: withdrawn or expired
    AwaitingConfirmation --> Closed: withdrawn or expired
    Confirmed --> [*]: a real round exists
```

- **The guest confirms a specific version.** The confirmation names the version they read. If the host changed the time meanwhile, it is refused and the new terms are shown.
- **The round is created by the confirmation.** The guest's only way in is their seat in that one round.
- **Material changes need agreement.** A new time, cost, group or club requirement waits for the guest. Other edits apply at once.
- **One rule decides who may ask.** The same condition is used when showing the button, sending, choosing recipients, filling a member's inbox and accepting. Five separate versions of it would drift apart.

## Privacy is part of correctness

Being a member of a club is private, so ordinary answers have to be checked for what they reveal.

- A decline is anonymous unless that member had already written.
- When only a few members received a request, the app does not say how many are left to answer. A small number could be narrowed down to a person.
- Each conversation belongs to two people. For anyone else, including other members, it does not exist: the answer is the same as for an identifier that was never used.

Some inference is unavoidable. Anyone who sees a round at a private club can tell that its host plays there. These cases are written down, not hidden.

## When people act at once

| Race | Result |
|---|---|
| Several members accept | One host. The request row is locked and the first commit wins |
| Accept against withdraw, expiry or block | One outcome, the same for both sides |
| Confirm against the host stepping back | Either a round exists or it does not, never half |
| The same confirmation sent twice | The second returns the first result |

Each row is a PostgreSQL test. Separate privacy tests check that responses, events and notifications do not identify a member who declined.

## Tradeoffs

- It takes more steps than "accept and you are in". The extra step is where both people agree on the same thing.
- The server cannot know whether the club approved the visit. The app says it does not book tee times.
- Expiry is worked out when a request is read, and saved by a sweep every two minutes. Reads are right even if the sweep is late.
