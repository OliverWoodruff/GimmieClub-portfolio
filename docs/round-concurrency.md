# Filling a round safely

[Back to README](../README.md)

## The problem

A round has a few seats, and they fill in several ways: a golfer joins, the host accepts a request, or someone takes up an invitation. Meanwhile the host may cancel, one golfer may block another, or an account may be suspended.

Each is simple alone. The bugs live between them: five people in a four-person round, or a pending request on a cancelled one.

## Why the obvious approach fails

Count the golfers, compare with the limit, insert a row. Under PostgreSQL's default isolation level, two requests can both count three and both insert.

A unique constraint stops one golfer joining twice. It does not stop a fifth golfer joining once.

## The approach

```mermaid
flowchart LR
    A["Lock the golfer and host<br/>(shared, fixed order)"] --> B["Lock the round<br/>(exclusive)"]
    B --> C["Check again:<br/>open, visible, eligible,<br/>has space"]
    C --> D["Add the seat"]
    D --> E["Update the chat, invitation<br/>and pending requests"]
    E --> F["Commit"]
    classDef b fill:#244B3A,stroke:#1F3D2B,color:#F4F1E9
    class A,B,C,D,E,F b
```

Joins, approvals and invitations follow this order. A golfer leaving takes the round lock but not the golfer locks, because nobody is being let in.

**The round lock** makes seat changes in one round take turns. The isolation level is `READ COMMITTED`, so the checks after the lock see whatever the previous holder committed.

**The golfer locks** cover what the round cannot see, such as a block or a suspension being applied at that moment.

## What the locks cost

Two joins to different rounds normally run side by side, because shared locks do not exclude each other. They are not fully independent, though:

| Golfer row locked by | PostgreSQL mode | Conflicts with a join's shared lock |
|---|---|---|
| Another join, or a direct message | `FOR SHARE` | No |
| A foreign key check | `FOR KEY SHARE` | No |
| A block, a new connection, a ranking save, a suspension | `FOR NO KEY UPDATE` | **Yes** |

So a host who blocks someone, or saves a personal ranking, briefly holds up joins to every round they host. These transactions are short, and they touch one golfer's rounds, not everyone's. I accepted that cost for a simpler rule about who may join.

## Choosing the lock mode

The obvious exclusive lock on a golfer is `FOR UPDATE`. It is stronger than this needs. It conflicts with `FOR KEY SHARE`, which PostgreSQL takes on a parent row for every foreign key check, so inserting a message or invitation that points at a locked golfer has to wait. In some orders, two transactions then wait for each other.

`FOR NO KEY UPDATE` fits better: two such locks still exclude each other, and foreign key checks pass.

The lock mode and the fixed order remove the deadlock cycles I identified and tested. They are backed by two more measures: blocking a golfer retries if PostgreSQL cancels it to break a deadlock, and lock waits have a time limit in the production settings.

## What the database enforces, and what the code does

| Rule | Enforced by |
|---|---|
| One seat for each golfer in a round | Unique constraint |
| One pending request or invitation for each golfer in a round | Unique constraint |
| Guests fewer than the round's size | Check constraint |
| **Total golfers within capacity** | **Application code, under the round lock** |
| Not blocked, active, eligible for the club | Application code, under the locks |

Capacity depends on the whole roster, which a row-level constraint cannot see. Joins, approvals and invitations therefore share one service and one lock.

## Alternatives

| Option | Why not |
|---|---|
| Stored seat counter | One more value to keep in step with the roster, and it says nothing about blocks |
| `SERIALIZABLE` isolation | Correct in principle. Every path would then need to retry failed transactions |

## Tests

- Golfers race for one seat, and exactly one gets it. The same for competing approvals, and for three seats with more golfers than seats.
- On PostgreSQL, joins and approvals race a cancellation, a block, an account deletion, a suspension and a revoked membership. The assertions check the end state.
- Deadlock tests run the risky orders on purpose, and were shown to fail with the stronger lock.

These cover the interleavings I identified as risky.
