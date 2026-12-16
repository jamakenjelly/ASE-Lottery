# Lottery — Change Log

## Version 2.1 — 14 July 2026

- Updated for the Aquatica API build and ArkShop V3.04.
- Uses ArkShop's loaded points functions; Lottery has no MySQL password, ODBC driver, or separate database client.
- Stores one cross-map lottery state in `SharedStateFile`.
- Starts each round with a random pool amount from `RandomBonusMin` to `RandomBonusMax`.
- Adds every ticket cost to the pool and awards the final pool to the winner.
- Refunds tickets when `MinPlayers` is not reached.
- Added shared start, ticket-purchase, winner, and cancellation announcements for every running server using the same state file.
- Commands: `/lottery` and `/lotteryinfo`.
