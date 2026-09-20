# Rules

*Chinos* is played in Spanish bars with three pebbles; the English release of the
original called it *Spoof* and used coins. The rules are the same either way.

## A round

1. **Hide.** Every player takes nought, one, two or three coins into their hand and
   closes their fist. Nobody sees how many anyone else took. Everyone commits at the
   same time.
2. **Call.** In turn, each player says what they think the **total** across all hands
   is. Two constraints:
   - **At least what you are holding.** You know you have that many, so a lower call
     would be a lie. The original's error for this read *"Number too small — are you
     a liar?"*, and that wording is kept.
   - **Not a call already made.** Calls are unique, so at most one player can be
     right.
3. **Open.** Whoever called the exact total wins the round. If nobody did, the round
   is replayed — no score changes.

The highest total possible is `3 × players`, so with three players calls run 0 to 9.
The picker only ever offers calls that are currently legal.

## Turn order

Each player gets a random seat number when the match starts. The lowest seat calls
first, ties broken on player id so every device agrees.

After each round the player who called first is moved to the back of the queue, so
the disadvantage of calling first — you have the least information — rotates around
the table. The original did this in `changeOrder()`, and the port keeps it.

## Match formats

### Tournament (`BESTOF`)

Rounds keep going until somebody reaches the target number of round wins:

```
target = players is even ? players / 2 + 1
                         : (players + 1) / 2 + 1
```

| Players | Wins needed |
| --- | --- |
| 2 | 2 |
| 3 | 3 |
| 4 | 3 |
| 5 | 4 |
| 6 | 4 |

This is `numMinRoundsToWin` from the original, unchanged. Nobody leaves the table;
the players strip shows each score as `won/target`.

### Last lost (`LASTLOST`)

Winning a round gets you **out**. The table shrinks as players win their way clear,
and when only one player is left in, that player loses the match.

Because the table shrinks, so does the highest possible total: drop from three
players to two and the maximum call falls from 9 to 6.

## What the port tightened

The original's rule checks had two gaps, both fixed here:

- **Hidden count was never validated.** The check read
  `if (num < 0 && num > 3)`, which can never be true, so any value would have been
  accepted. The port validates `0...3`.
- **Calls had no upper bound.** The two digit wheels allowed anything up to 99, so a
  player could call 47 at a three-player table. The port caps calls at
  `3 × active players`, which is the most that can be on the table.

Both are enforced in `ChinosGame` and covered by tests, so a malformed message from
a peer is rejected rather than trusted.
