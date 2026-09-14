Welcome to the PikaStats-1.21.11 wiki!
# PikaStats — Wiki

A client-side Fabric mod for **Minecraft 1.21.9 till 1.21.11** that shows [PikaNetwork](https://pika-network.net/)
player statistics right in your chat, powered by the public stats API at
`stats.pika-network.net`.

![Minecraft](https://img.shields.io/badge/Minecraft-1.21.9-green)
![Loader](https://img.shields.io/badge/Loader-Fabric-blue)
![Side](https://img.shields.io/badge/Side-Client%20only-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## Table of contents

1. [What is PikaStats?](#what-is-pikastats)
2. [Requirements](#requirements)
3. [Installation](#installation)
4. [Commands](#commands)
5. [Reading the output](#reading-the-output)
6. [How player lookup works](#how-player-lookup-works)
7. [Errors & troubleshooting](#errors--troubleshooting)
8. [FAQ](#faq)
9. [Data source & privacy](#data-source--privacy)
10. [Building from source](#building-from-source)
11. [For developers](#for-developers)
12. [Changelog](#changelog)

---

## What is PikaStats?

PikaStats lets you check any PikaNetwork player's **BedWars** statistics without
leaving the game. Type `/pika <player>` in chat and the mod fetches that
player's live stats from PikaNetwork's public stats website and prints them as
nicely colored chat lines.

It is useful for quickly sizing up an opponent (are they a real low-WLR player
or a smurf?), checking your own progress, or settling "how many finals do you
have?" arguments mid-game.

**At a glance**

- `/pika <player>` — BedWars stats for any PikaNetwork player
- `/pika` — BedWars stats for yourself
- Shows wins, losses, WLR, final kills/deaths, FKDR, kills, deaths, KDR,
  beds destroyed, games played and best winstreak
- Shows the player's rank prefix and Pika level
- Player names are clickable → opens their profile on `stats.pika-network.net`
- 100% client-side: nothing is sent to the server you are playing on

---

## Requirements

| Requirement | Version |
|---|---|
| Minecraft | **1.21.x** (built for 1.21.9) |
| Mod loader | [Fabric Loader](https://fabricmc.net/use/) ≥ 0.16.14 |
| Fabric API | `0.134.1+1.21.9` or newer for 1.21.9 |
| Java | **21** or newer (required by 1.21.9 anyway) |
| Internet access | Needed at lookup time to reach `stats.pika-network.net` |

---

## Installation

1. Install the [Fabric Loader](https://fabricmc.net/use/) for Minecraft **1.21.9**
   (the installer can add it to your existing instance).
2. Download [Fabric API](https://modrinth.com/mod/fabric-api) for 1.21.9 and
   drop it into your `mods` folder:
   - Windows: `%appdata%\.minecraft\mods`
   - Linux: `~/.minecraft/mods`
   - macOS: `~/Library/Application Support/minecraft/mods`
3. Drop `pikastats-1.0.0.jar` into the same `mods` folder
   (download a release or [build it yourself](#building-from-source)).
4. Launch the game. In the latest log you should see:
   `PikaStats loaded - use /pika <player> to fetch BedWars stats from stats.pika-network.net`

> Using a launcher (MultiMC, Prism, Modrinth App)? Add a Fabric 1.21.9
> instance, then add both jars on the instance's mods screen.

---

## Commands

PikaStats registers a single **client-side** command: `/pika`.

| Command | Description |
|---|---|
| `/pika <player>` | Fetch BedWars stats for `<player>`. Any capitalization works. |
| `/pika` | Fetch BedWars stats for your own username. |

Notes:

- The command runs entirely on your client and is **never sent to the server**,
  so it works on PikaNetwork, any other server, or a singleplayer world.
- You must be inside a world to open chat and run it (like any command).
- `/pika` with no argument needs to know your username, so it also requires
  being connected to a world; otherwise it asks you to use `/pika <player>`.

---

## Reading the output

```
[PikaStats] Fetching BedWars stats for ShadowedLeaves...
[PikaStats] [Iron] ShadowedLeaves's BedWars stats (total, all modes) Lv43
[PikaStats] Wins: 28  |  Losses: 365  |  WLR: 0.08
[PikaStats] Final kills: 210  |  Final deaths: 351  |  FKDR: 0.60
[PikaStats] Kills: 684  |  Deaths: 1325  |  KDR: 0.52
[PikaStats] Beds destroyed: 220  |  Games played: 420  |  Best winstreak: 7
```

| Line | Meaning |
|---|---|
| Header | Player's rank prefix (as colored on the website), clickable username, and Pika level (`Lv43`) |
| Wins / Losses / **WLR** | Games won vs. lost and the win/loss ratio |
| Final kills / Final deaths / **FKDR** | The classic BedWars skill metric |
| Kills / Deaths / **KDR** | Overall kill/death ratio |
| Beds destroyed / Games played / Best winstreak | Hustle stats: beds broken, total games, longest consecutive win run |

Ratios are shown with two decimals; a 0-death denominator is reported as the
raw numerator (perfect K/D) rather than infinity.

The stats are always **BedWars, all modes combined (total)** — the same numbers
as the *All Time / All Modes* view on the website.

---

## How player lookup works

PikaNetwork's API has a quirk: the profile endpoint matches names
case-insensitively, but the per-stat leaderboard endpoint only matches the
**exact canonical capitalization** — asking for `strafes_` returns empty stats
even though the player `Strafes_` exists.

PikaStats handles this for you:

1. It resolves the profile for whatever capitalization you typed.
2. It reads the canonical username from the profile (`Strafes_`).
3. It queries the stats with the canonical name, so numbers are always correct.

That means `/pika strafes_`, `/pika STRAFES_` and `/pika Strafes_` all produce
identical, correct results, and the displayed username is always the real one.

---

## Errors & troubleshooting

| Message | Cause | What to do |
|---|---|---|
| `Player not found on PikaNetwork.` | The API returned 404 | Check the spelling — the name may not exist on Pika (players who never joined Pika have no profile). |
| `Rate limited by the PikaNetwork API - wait a moment and try again.` | The API returned 429 | Wait ~30–60 seconds and try again; avoid spamming lookups. |
| `PikaNetwork API returned HTTP <code>.` | Unexpected server response | Retry later; if it persists, the website may be down. |
| `Could not reach stats.pika-network.net: ...` | Network/DNS/firewall failure | Check your internet connection, VPN, or firewall. |
| `That does not look like a Minecraft username.` | Empty or >16 character input | Minecraft usernames are 1–16 characters. |
| All stats are 0 but the player clearly has stats | You are running an **old 1.0.0 jar** from before the case-sensitivity fix | Rebuild/re-download the current jar (see [lookup](#how-player-lookup-works)). |

Still stuck? Run the game with the `pikastats` logger visible
(`logs/latest.log`) and look for `Failed to deliver stats for ...` lines.

---

## FAQ

**Does this work only for me, or for every player?**
Every player. Any PikaNetwork account can be looked up with `/pika <player>`.

**Will the server see me using it?**
No. `/pika` is a client-side Fabric command; it never leaves your game. The
only network traffic is your client → `stats.pika-network.net`, same as opening
the website in a browser.

**Can I get banned for this?**
The mod only reads the same public stats pages the website shows everyone. It
does not automate gameplay, send server commands, or touch anti-cheat. That
said, it is a third-party tool not affiliated with PikaNetwork — use common
sense and their rules.

**Does it show SkyWars/other modes?**
Currently BedWars only (all modes, total). More game modes are a natural next
step — the API supports `?type=skywars` etc.

**Can I use interval filters like Weekly/Monthly?**
Not yet; the mod always uses `interval=total` (All Time).

**Does it work on other Minecraft versions?**
It targets 1.21.9 (`~1.21.9` in the mod manifest). Changing
`minecraft_version`/`yarn_mappings` in `gradle.properties` and rebuilding often
works for nearby 1.21.x versions, but only 1.21.9 is tested.

**Is my own data sent anywhere?**
No. The mod stores nothing, has no config, and only makes read-only GET
requests to the public API.

---

## Data source & privacy

All data comes from the publicly available PikaNetwork stats API:

| Endpoint | Used for |
|---|---|
| `GET /api/profile/{name}` | Username (canonical), rank prefix, level |
| `GET /api/profile/{name}/leaderboard?type=bedwars&interval=total&mode=ALL_MODES` | Per-stat totals |

- Requests are plain GETs with a `User-Agent: PikaStats-Mod/1.0` header.
- HTTP calls run on a background thread; results are printed back on the
  client/render thread, so lookups never freeze your game.
- The API is rate limited; the mod surfaces `429` as a friendly message
  instead of retrying aggressively.

This mod is **not** affiliated with, endorsed by, or partnered with
PikaNetwork or Mojang.

---

## Building from source

Requires **Java 21** (Gradle and everything else is bootstrapped by the wrapper).

```bash
./gradlew build          # Windows: gradlew.bat build
```

The mod jar lands in `build/libs/pikastats-1.0.0.jar`.

---

## For developers

**Project layout**

```
pikastats/
├── build.gradle                       # Loom 1.17.20 (fabric-loom-remap), Fabric API dep
├── gradle.properties                  # Versions: MC 1.21.9, yarn build.1, loader 0.19.5
└── src/client/
    ├── java/dev/buffy/pikastats/
    │   ├── PikaStatsClient.java       # ClientModInitializer, registers the command
    │   ├── PikaCommand.java           # /pika command, chat formatting, click/hover events
    │   ├── PikaApi.java               # HTTP client, error mapping, canonical-name logic
    │   ├── PlayerStats.java           # Immutable stats record + JSON parsing
    │   └── PikaSmoke.java             # Dev-only live smoke test (excluded from the jar)
    └── resources/
        └── fabric.mod.json            # Mod metadata, client-only, depends: fabric-api
```

**Threading model** — the command handler dispatches `PikaApi.fetchBedwarsStats`
via `CompletableFuture.supplyAsync` and hops back with
`MinecraftClient.execute`, so chat output happens on the client thread.

**Live smoke test (no Minecraft needed)** — verifies fetch + parse against the
real API:

```bash
./gradlew compileClientJava
java -cp "build/classes/java/client;build/classes/java/main;<path-to-gson.jar>" \
  dev.buffy.pikastats.PikaSmoke <player>
```

(On Linux/macOS use `:` instead of `;` in the classpath.)

**Useful knobs** — all versions live in `gradle.properties`
(`minecraft_version`, `yarn_mappings`, `loader_version`, `loom_version`,
`fabric_api_version`, `mod_version`). Note: Loom ≥ 1.18 targets the new
non-obfuscated 26.x Minecraft versions and needs Java 25; for 1.21.9 stay on
the `net.fabricmc.fabric-loom-remap` plugin at 1.17.x with Java 21.

---

## Changelog

### 1.0.0
- Initial release.
- `/pika <player>` and `/pika` client commands with colored chat output.
- BedWars stats (all modes, total): wins, losses, WLR, final K/D, FKDR, K/D,
  beds destroyed, games played, best winstreak, rank prefix and level.
- Clickable player names linking to `stats.pika-network.net`.
- Case-insensitive player lookup via canonical-name resolution (fixes lowercase
  names returning all-zero stats).
- Friendly errors for unknown players, rate limiting, and network failures.
