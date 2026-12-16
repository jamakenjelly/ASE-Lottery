# ASE-Lottery

Shared MySQL ArkShop-points lottery with a random bonus

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Commands**
- `/lottery` (chat)
- `/lotteryinfo` (chat)

**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `Sender`: Name shown before this plugin's in-game chat messages.
- `SharedStateFile`: Shared JSON state file used to keep one lottery pool synced across every server in the cluster (all servers must point at the same shared path). Locked with a named mutex ("ArkLotterySharedState") while being...
- `TicketPrice`: ArkShop points cost per ticket. Spent via ArkShop's exported SpendPoints function - ArkShop must load before this plugin.
- `MinutesToRun`: How long a round stays open for ticket sales once it starts, in minutes.
- `MinPlayers`: Minimum number of players who must have bought a ticket for the round to actually pay out. If fewer entered when the round ends, every ticket is refunded instead and the round is cancelled.
- `WinPercentage`: Percentage of the pool paid out to the winner (100 = the whole pool).
- `RandomBonusMin`: A new round starts with a random bonus added to the pool before any tickets are sold, chosen uniformly between these two values.
- `StatusIntervalSeconds`: Reserved for periodic status ticks - not currently used to send any message on its own; use /lotteryinfo to check pool/time remaining.
- `CooldownMinutes`: Cooldown between the end of one round and the start of the next, in minutes.

Needs: ArkShop.

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/Lottery/` and run `plugins.load Lottery` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
