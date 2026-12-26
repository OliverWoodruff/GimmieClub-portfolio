# When a host can no longer host

[Back to README](../README.md)

## The problem

A round at a private club depends on its host being a member. Memberships end, and accounts get suspended. By then three other people may have a tee time on Saturday.

## Why the simple answers fail

- **Do nothing**, and golfers drive to a club that turns them away.
- **Cancel at once**, and rounds the club would still honour are lost. A clerical mistake that is fixed an hour later has already ruined the day.
- **Ask everyone and wait**, and a single golfer who never answers blocks the group.

## The approach

The round goes **on hold**. It leaves Discover, nobody new can join, and everyone in it is told once, without the reason.

```mermaid
flowchart TB
    L["Host loses membership<br/>or is suspended"] --> Q{"Under 3 hours<br/>to the tee time?"}
    Q -->|yes| X["Cancelled at once,<br/>everyone told"]
    Q -->|no| H["On hold"]
    H --> R["Membership or account restored:<br/>hold lifted"]
    H --> V["Host says it can still go ahead"]
    H --> D1["Deadline, no word from the host:<br/>cancelled"]
    V --> G["Each golfer confirms<br/>their own place"]
    G --> OK["Goes ahead with<br/>those who confirmed"]
    classDef b fill:#244B3A,stroke:#1F3D2B,color:#F4F1E9
    classDef w fill:#F1DFB5,stroke:#8A5300,color:#1B2420
    class L,H,V,G,OK,R b
    class X,D1 w
```

- **Everyone answers for themselves.** At the deadline the round goes ahead with those who confirmed. Silence costs only the silent golfer's place.
- **The deadline is normally 48 hours before the tee time.** If the hold starts later, golfers get 12 hours to answer, but never past 3 hours before the tee time, because people may be travelling.
- **Fraud is different.** If a membership was never real, an administrator can cancel the host's rounds at that club straight away, with a recorded reason.
- **Reasons stay private.** Golfers learn that the round is affected, not why.

## Keeping it correct

The dangerous moment is a host giving their word while their account is being suspended. If the two interleave badly, a suspended host's round goes ahead.

So the host is checked again, under a lock, at every step: when they give their word, when a golfer confirms, and when the deadline arrives. If they lose anything more after giving their word, that word and every confirmation are wiped and golfers are asked again.

The same logic runs whichever way the host was lost: a revoked membership, an end date, a restricted course, a suspension, or a member removing the club themselves.

## Tests

PostgreSQL tests race a suspension against the host's word, a guest's confirmation, a new membership approval and the deadline. Others check that golfers confirming at the same time settle the round once, and that a fraud cancellation wins over whatever else is in progress.

## Tradeoffs

- Holds are settled by a sweep every two minutes, so a deadline can take effect slightly late.
- This is a lot of behaviour for a rare event. It earned its place because the failure happens to people who are already in their cars.
- The time limits are product judgments. They are settings, and real use may change them.
