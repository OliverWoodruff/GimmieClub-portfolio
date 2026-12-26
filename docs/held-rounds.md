# When a host can no longer host

[Back to README](../README.md)

## The problem

A round at a private club depends on its host being a member. Memberships end, and accounts get suspended. By then other people may have a tee time on Saturday.

## Why the simple answers fail

- **Do nothing**, and golfers may drive to a club that turns them away.
- **Cancel at once**, and a clerical mistake that is fixed an hour later has already ruined the day.
- **Wait for everyone**, and one golfer who never answers blocks the group.

## The approach

The round goes **on hold**. It leaves Discover, nobody new can join, and everyone in it gets a notification that does not say why.

```mermaid
flowchart TB
    L["Host loses membership<br/>or is suspended"] --> Q{"Under 3 hours<br/>to the tee time?"}
    Q -->|yes| X["Cancelled in the same<br/>transaction"]
    Q -->|no| H["On hold"]
    H --> R["Membership or account restored:<br/>hold lifted"]
    H --> V["Host says it can still go ahead"]
    H --> D1["Deadline, no word from the host:<br/>cancelled"]
    V --> G["Each golfer confirms<br/>their own place"]
    G --> OK["All confirmed, or deadline:<br/>goes ahead with those who did"]
    classDef b fill:#244B3A,stroke:#1F3D2B,color:#F4F1E9
    classDef w fill:#F1DFB5,stroke:#8A5300,color:#1B2420
    class L,H,V,G,OK,R b
    class X,D1 w
```

- **Everyone answers for themselves.** Silence costs only the silent golfer's place. If nobody confirms, the host keeps the round and can cancel it.
- **The deadline is normally 48 hours before the tee time.** If the hold begins later, or the host answers later, golfers get 12 hours, but never past 3 hours before the tee time.
- **A suspended host cannot vouch.** Only one whose membership ended can say the club will still honour the visit.
- **Fraud is different.** When revoking a membership that was never real, an administrator can cancel that host's upcoming rounds at the club at once. A reason is required and recorded.

## Keeping it correct

The dangerous moment is a host giving their word while their account is being suspended. So the host's account is locked and checked at each step: their word, each golfer's confirmation, and the deadline. If the host loses anything more after giving their word, that word and every confirmation are wiped, and golfers are asked again.

## Who does what, and when

| Step | When it happens |
|---|---|
| Hold or immediate cancellation | In the transaction that ended the membership or suspended the account |
| Notifications in the app | Saved in that same transaction |
| Push notifications | Sent after it commits, best effort |
| Deadlines | A job looks for due rounds every two minutes, then locks and checks each one again |

The job works from what is saved in the database, not timers in memory. A deadline that passes during a restart is picked up on the next run, up to the tee time.

## Tests

PostgreSQL tests race a suspension against the host's word, a guest's confirmation and a membership approval, and race the deadline against a membership being restored and a late confirmation. Others check that golfers confirming together settle the round once, and that a fraud cancellation wins.

## Tradeoffs

- This is a lot of behaviour for a rare event. It earned its place because the failure reaches people who may already be on their way.
- The time limits are product judgments, kept as settings.
