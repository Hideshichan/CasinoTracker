# CasinoTracker

A mod for **Schedule I** that tracks your casino stats and shows them in an app on the in-game phone. Written in C#.

> **Note:** I made this a while ago and it might not work on the newest version of the game.

**Download:** [CasinoTracker on Thunderstore](https://thunderstore.io/c/schedule-i/p/Hideshichan/CasinoTracker/)

## What it tracks

| Game | Stats |
|---|---|
| Slots | Spins, wins, losses, amount spent, profit, win rate, average profit per spin, and mini, small, big and jackpot wins |
| Blackjack | Plays, wins, losses, pushes, amount spent, profit, win rate and average profit per play |
| Ride The Bus | Plays, amount spent, profit, average profit per play, and the round you finished at (1 to 4) |

Stats are saved as JSON files, one for each game.

## Requirements

- Schedule I (Il2Cpp version; it may also work on Mono, but I can't guarantee it)
- MelonLoader
- S1API (Il2Cpp version)

## Installation

1. Install MelonLoader and S1API.
2. Download the zip from [Thunderstore](https://thunderstore.io/c/schedule-i/p/Hideshichan/CasinoTracker/) and extract it.
3. Copy the `CasinoTracker` folder and `CasinoTracker.dll` into the game's `Mods` folder.

## How it works

The mod uses Harmony patches to run extra code when each casino game finishes a round. It updates the totals, saves them and refreshes the phone app.

## Licence

MIT
