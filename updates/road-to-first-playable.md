# Road to the first playable

## December 15–16: One courtyard, one raid
We narrowed the first playable to an overgrown factory courtyard with one supply crate, one zombie, and a North Gate extraction point. Automated checks verified that you can’t extract before collecting the loot and that re-entering the exit doesn’t bank it twice.

## December 17: Loot, loss, and squad extraction
In an assisted run of the packaged build, a player looted the crate, extracted, and still had the banked items after reloading. A failed run banked nothing. These tests used developer assistance, so they don’t tell us whether a first-time player can find the route unaided.

We also fixed a squad extraction issue: eligible teammates can use the same exit after one teammate collects the crate reward, without duplicating loot. The fix passed automated checks and is included in the latest Windows build.

## December 18: Windows build and local join
The updated Windows player and dedicated-server builds were packaged. The server loaded the courtyard, and one fresh player profile joined on the same PC. See the [Windows build update](2026-12-18-factory-courtyard.md).

## What’s next
Run a full raid with two players on separate PCs, verify both extraction outcomes, and watch a first-time player find the crate and exit without coaching. There’s no public download or release date yet.
