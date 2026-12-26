# Filling a round safely

[Back to README](../README.md)

## The problem

A round has a few seats, and seats change hands in many ways. A golfer joins directly, the host accepts a request, or an invitation is taken up. At the same moment the host may cancel, a golfer may block another, or an account may be deleted.

Each of these is simple alone. The bugs live between them: five people in a four-person round, a pending request on a cancelled round, or two golfers who blocked each other sharing a tee time.

## Why the obvious approach fails

Count the golfers, compare with the limit, insert a row. Two requests can both count three, both see a free seat, and both insert.

A unique constraint does not help. It stops one golfer joining twice, not a fifth golfer joining once. And a check made before the write says nothing about a cancellation or a block that commits in between.

## The approach

Every path that seats or invites a golfer does the same things in the same order. A golfer leaving needs only the round lock, because nobody is being let in.

```mermaid
flowchart LR
    A["Lock the golfers involved<br/>(shared, fixed order)"] --> B["Lock the round"]
    B --> C["Check again:<br/>open, visible, eligible,<br/>not blocked, has space"]
    C --> D["Add the seat"]
    D --> E["Update the chat, invitation<br/>and pending requests"]
    E --> F["Commit"]
    classDef b fill:#244B3A,stroke:#1F3D2B,color:#F4F1E9
    class A,B,C,D,E,F b
```

- **The round lock** makes seat changes in one round take turns. Rounds do not wait for each other.
- **The golfer locks** cover what a round lock cannot see: blocks, suspensions and account deletion. They are shared, so unrelated activity by the same golfer is rarely held up.
- **Checks happen after the locks**, not before.
- **Side effects share the transaction.** If the seat is rolled back, so are the chat line and the settled invitation.

## Alternatives

| Option | Why not |
|---|---|
| Count without a lock | Overfills under contention |
| A stored seat counter | Fast, but one more value to keep in step with the real roster, and it covers neither blocks nor cancellations |
| Serializable isolation | Correct in principle. It moves the work into retrying failed transactions on every path |

## The lock that was too strong

The first version locked users with `FOR UPDATE`. In PostgreSQL that conflicts with the lightweight lock every foreign key check takes. Inserting a message or an invitation that mentions a locked golfer had to wait, and with the wrong timing two transactions waited for each other.

PostgreSQL detected the deadlock and cancelled one side, so no data was wrong. The fix was the weaker `FOR NO KEY UPDATE`: two blocks still exclude each other, and foreign key checks pass. The tests that had proved the deadlock were rewritten to prove its absence, and they fail with the old lock.

## Tests

- Many golfers race for one seat: exactly one gets it. The same for several approvals racing, and for three seats with more golfers than seats.
- On real PostgreSQL, a join or an approval races a cancellation, a block, an account deletion, a suspension and a revoked club membership. The assertions describe the end state, such as "never a pending request on a cancelled round".

H2 is not enough for this. It has no `FOR NO KEY UPDATE`, so a lock mistake can pass on H2 and fail in production.

## Tradeoffs

- Popular rounds serialize their joins. With a handful of seats, the queue is short.
- The lock order is a convention that every new feature has to follow. Review and tests hold it, not the database.
- The database does not enforce capacity. Code that skipped the service could overfill a round.
