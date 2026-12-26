# Faster course rankings

[Back to README](../README.md)

## The problem

A course's rank depends on every other course. The score is a weighted average that pulls courses with few reviews towards the overall mean, so one review can move many of them.

Calculating this in SQL each time someone opens a course is correct, and quick with a small amount of data. I measured what happens with a large one.

## How it was measured

| | |
|---|---|
| **Data** | 50,000 courses, 500,000 reviews, 20,000 golfers, one conversation of 50,000 messages, all generated |
| **Machine** | One Apple Silicon laptop running PostgreSQL 17 and the application |
| **Conditions** | Warm database cache, no concurrent load |
| **SQL time** | PostgreSQL's own execution time, from `EXPLAIN ANALYZE` |
| **Service time** | Measured inside the running application, database calls included |

These are database and service times, not network or full HTTP response times. They compare designs on one machine and are not production figures.

## Rankings

| Reading one course's ranking | Time | Kind |
|---|---|---|
| Before, on every request | 411 to 470 ms | SQL time |
| After, snapshot in memory (warm) | 1.2 ms average over 200 courses | Service time |
| After, snapshot missing (cold) | 637 ms | Service time |

SQL time and service time are different measurements, so I do not quote a ratio between them. The full calculation still runs, but on the first read after a change or after 60 seconds, not on every page.

## How the snapshot stays correct

A time limit alone would leave a golfer wondering where their review went. So each snapshot carries a generation number:

1. Read the current generation, then run the query.
2. A change to a review, course or club raises the generation when its transaction ends.
3. A snapshot from an older generation is not used.

A load that races a new review either saw it or carries an outdated number. A transaction that changed reviews skips the cache. When many requests miss together, one loads and the others wait.

**The generation belongs to one application instance.** It lives in memory beside the snapshot, and the 60-second limit bounds the age of a snapshot whatever changed the data. That suits a ranking. Permissions are never cached this way.

## Conversations

Sorting history by time and then by sequence number matches no index, so PostgreSQL reads the whole conversation to return thirty messages. The number alone is the true order, and it is indexed.

| First page, SQL time | Before | After |
|---|---|---|
| Direct conversation, 50,000 messages | 12.5 ms | 0.02 ms |
| Circle, 50,000 messages | 8.6 ms | 0.02 ms |

The figures are for the page query. Each request also runs a count, about 5 ms at that size.

## An index I decided against

Course search takes about 120 ms of SQL time across 50,000 courses. I tried trigram indexes: rare terms became nearly instant, common ones took between half and most of the original time, and two-letter searches got slower. The gain was too uneven to justify the extra indexes, so I kept the simple query.

## Tests

The cached ranking is compared with the original SQL. Race tests load the cache while a review commits, and tests fail when invalidation is turned off.

## Tradeoffs

- The first request after a change waits for a full load. In return, a golfer who posts a review sees it counted.
- Refreshing in the background would hide that wait, at the price of showing slightly old rankings.
