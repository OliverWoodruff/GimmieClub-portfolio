# Fast reads without stale rankings

[Back to README](../README.md)

## The problem

A course's rank depends on every other course. The score is a weighted average that pulls courses with few reviews towards the overall mean, so one new review can move many of them.

The first version calculated the ranking in SQL whenever someone opened a course. It was correct, and with test data for a few courses it was instant.

## Measuring it

I loaded a disposable PostgreSQL 17 database with 50,000 courses, 500,000 reviews and conversations of 50,000 messages, then read the query plans. These are laptop measurements with a warm cache. They show what changed, not what a production server would do.

| Read | Before | After |
|---|---|---|
| Course page, ranking calculated each time | 411 to 470 ms | 1.2 ms average when cached, 637 ms on a cold load |
| First page of a 50,000-message conversation | 12.5 ms | 0.02 ms |
| First page of a 50,000-message Circle | 8.6 ms | 0.02 ms |

## Rankings: one snapshot, retired by commits

The server keeps one ranking snapshot in memory and derives course pages and ranking lists from it.

A plain time limit would leave a golfer wondering where their review went. So each snapshot carries a generation number:

1. Read the current generation, then run the query.
2. A change to a review, course or club raises the generation when its transaction ends.
3. A snapshot from an older generation is never served.

The order matters. A load that races a new review either saw it, or carries a number that is already out of date. A transaction that changed reviews itself skips the cache, so it cannot store something uncommitted. When many requests miss together, one loads and the others wait.

## Conversations: sort by what is indexed

History was sorted by time and then by sequence number, which no index matched. PostgreSQL read the whole conversation to return thirty messages.

Messages are numbered under a lock, so the number alone is the true order. Sorting by it uses the existing index backwards. It also fixed a subtle bug: if a server's clock stepped back, messages could appear out of order.

## What I left alone

Course search takes about 120 ms across 50,000 courses. I tried trigram indexes. Rare terms became nearly instant, common ones took between half and most of the original time, and two-letter searches got slower. With a much smaller catalogue expected at launch, I kept the simple query and wrote down the numbers.

## Tests

The cached ranking is compared with the original SQL as an oracle. Race tests load the cache while a review commits, and they fail if invalidation is turned off.

## Tradeoffs

- The cache lives in each server's memory. With several servers, another server's change can take up to 60 seconds to appear.
- The first request after a change pays for a full load.
- Page totals are still counted on every request, about 5 ms in the largest conversation.
