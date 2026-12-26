# Authorization

[Back to README](../README.md)

Signing in establishes who a golfer is. This page is about what comes next: what that golfer may see and do. The rules are specific to this product, and they are GimmieClub's own code.

## The problem

Permissions here come from relationships that keep changing: a seat in a round, a connection, a club membership, a block. An answer that was right when the screen loaded may be wrong when the button is pressed.

## The approach

**Ask the current facts, not a copy.** On each request the server reads the account's status and role from the database. The service then checks the relationship.

| To do this | The golfer must currently |
|---|---|
| Read or write in a round's chat | Be its host or have a seat |
| Edit or cancel a round | Be its host |
| Host at a private club | Have an active membership covering that course |
| Read a hosting conversation | Be one of its two people |
| Send a direct message | Be connected, with neither side blocking the other |
| Review a membership claim | Be an administrator, and not the claimant |

**Check inside the lock when it can race.** For joins, approvals, sends and confirmations, the check that counts runs in the same transaction as the change, after the relevant rows are locked. A check on the screen only decides what to show.

**One definition for each rule.** Club membership has restricted courses and individual exceptions. One database view works them out, and every membership check reads it.

**Do not confirm what someone cannot see.** Chats, conversations and requests answer "not found" to outsiders, whether or not they exist. Not everything works this way: messaging someone you are not connected with says so plainly.

## Account-scoped state in the app

The server is the security boundary. The app has its own duty: two golfers may share a device, or one person may switch accounts.

- When the signed-in golfer changes, the app cancels requests in progress and clears cached data, drafts, unsent messages and the live connection before showing the next account.
- When a golfer leaves a round, the server tells the app to drop that chat from memory.

## Tests

Authorization has its own regression tests: blocked pairs in rounds, outsiders on chats and requests, revoked members with pending requests, and suspended accounts. Several run as races on PostgreSQL. App tests cover the reset between accounts.

## Tradeoffs

- Reading current facts costs queries on every request. I chose that over caching permissions and having to invalidate them.
- Rules live in the service layer, where they can use the same locks and transactions as the change they protect. That makes it the enforcement point, instead of database row policies.
