# Private club access

[Back to README](../README.md)

## The problem

Many private clubs allow guests who play with a member. A golfer wants to ask, and a member may want to say yes on their own terms. The system has to connect them without opening the club, exposing its members, or promising something nobody agreed to.

## Four permissions, kept apart

| Permission | How it is gained | What it allows |
|---|---|---|
| **Membership** | A person reviews the claim and approves it | Posting and joining rounds at that club, and hosting guests |
| **Hosting request** | Any golfer the member's settings admit may ask | A question. Nothing else |
| **Conversation** | A member writes to the golfer | Those two people can talk about that request |
| **Seat in a round** | The guest confirms the host's terms | One place in one round, and its group chat |

None of them turns into another. A guest who has played at a club five times is still not a member.

## Why accepting a request is not enough

The shortest design lets a member accept a request and gives the golfer access to the club. Then one yes to one morning becomes standing access, and nobody has agreed on a time, a cost or a group. So hosting is its own workflow: a private conversation with one host, then exact terms that the guest confirms.

## The approach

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
    Confirmed --> [*]: a round exists in GimmieClub
```

- **The guest confirms a version.** If the host changed the time meanwhile, the confirmation is refused and the new terms are shown.
- **Confirming creates the round**, in the same transaction.
- **Material changes need agreement.** A new time, cost, group or club requirement waits for the guest. Other edits apply at once.
- **One rule decides who may ask.** The same condition is used to show the button, send, choose recipients, fill a member's inbox and accept.

**Confirmed means the two golfers agree.** GimmieClub does not book the tee time and is not connected to any club's systems. The host arranges the visit with the club, and the app says so.

## Privacy

Being a member of a club is private, so ordinary answers were checked for what they reveal.

- A decline is anonymous unless that member had already written.
- When fewer than three members received a request, the app does not say how many are left to answer.
- Other members get the same answer for someone else's conversation as for one that never existed.

The aim is to reveal no more than the workflow needs. A visible round at a private club still implies that its host plays there.

## When people act at once

| Race | Tested result |
|---|---|
| Several members accept | One host. The request is locked and the first commit wins |
| Accept against withdraw, expiry or block | One outcome, the same for both sides |
| Confirm against the host stepping back | A round exists or it does not, never half |
| The same confirmation sent twice | The second returns the first result |

## Tradeoffs

- It takes more steps than "accept and you are in". The extra step is where both people agree on the same thing.
- Membership review is manual. It is slower than an automatic check, and puts a person behind each decision.
- Expiry is worked out when a request is read, and saved by a job every two minutes. Reads are right even if the job is late.
