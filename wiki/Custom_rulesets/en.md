# Custom rulesets

Besides osu!, osu!taiko, osu!catch, osu!mania and [osu!droid](/wiki/osu!droid), you can play **custom rulesets** on somtum.fun: game modes made by the community for osu!lazer, from [rulesets.info](https://rulesets.info/). Each one has its own leaderboards, rankings and profile tab here, with **star ratings and performance points (pp)** powered by **[Pla-ra](https://github.com/somtum-fun/plara)**.

## Supported rulesets {id=supported}

These are the rulesets somtum.fun ranks right now. Staff add more over time; the list in TumThai (see [below](#install)) is always the current one.

| Ruleset | What it is | Made by |
| :-- | :-- | :-- |
| [sentakki](https://github.com/LumpBloom7/sentakki) | Tap, hold and slide to the beat, inspired by maimai | LumpBloom7 |
| [Tau](https://github.com/taulazer/tau) | Sweep the beats with your paddle around a circle | taulazer |
| [Rush!](https://github.com/Beamographic/rush) | Loosely based on Muse Dash | Beamographic |
| [Hishigata](https://github.com/LumpBloom7/hishigata) | Block the chevrons coming at you | LumpBloom7 |
| [soyokaze](https://github.com/goodtrailer/soyokaze) | Like Genshin Impact's Ballads of Breeze mini-game | goodtrailer |
| [osu!fps](https://github.com/wuaht/osu-fps) | osu! in first person, based on McOsu's FPoSu | wuaht |
| [FPSosu!](https://github.com/theokrueger/FPSosu) | First-person aim training | theokrueger |
| [Swing](https://github.com/EVAST9919/lazer-swing) | A rhythm mode of its own | EVAST9919 |
| [Sandbox](https://github.com/EVAST9919/lazer-sandbox) | Fun things made with osu!framework (score-ranked only) | EVAST9919 |
| [bosu](https://github.com/EVAST9919/bosu) | Based on "I wanna be the Boshy" | EVAST9919 |
| [touhosu](https://github.com/EVAST9919/touhosu) | Based on Touhou | EVAST9919 |
| [keybosu!](https://github.com/egehankara/keybosu) | Turns your physical keyboard into the playfield — press each key as its square fills up (converts any osu! beatmap automatically) | egehankara |
| [osu!space](https://github.com/michioxd/osu-space) | 3×3 grid aim rhythm mode based on Sound Space and Rhythia | michioxd |

Each ruleset belongs to its developers. Report a bug in the gameplay itself on that ruleset's page; report a problem with scores, pp or leaderboards here to us.

## Installing a ruleset {id=install}

Custom rulesets work in **TumThai** (on Windows, Linux, macOS, Android, iOS and iPadOS) and **TumThai!Next** (on Windows, Linux, macOS and Android). They don't work in Somtum Client (`osu!(stable)`) or the 2008–2015 legacy clients.

1. Sign in to TumThai or TumThai!Next.
2. Open **Settings → General → Custom rulesets** and press **Install custom rulesets…**
3. Press **Install** next to a ruleset. It appears in the ruleset bar at the top of the screen right away, and its gameplay **keybindings** (such as `touhosu` movement, shoot, and focus keys) register immediately without restarting — open **`Settings → <Ruleset> → Configure...`** (or the Key Binding panel) to customize them anytime.

The same window shows when a ruleset has an **update**: press **Update**, then restart TumThai. Removing a ruleset also takes effect when TumThai restarts. If you spectate someone playing a ruleset you haven't installed yet, TumThai offers to download it for you.

Only the version somtum.fun ranks submits scores, so install and update rulesets from this window. TumThai warns you in-game right away if an installed ruleset is out of date or won't submit scores (click the notification to open **Custom rulesets** and update it). If a ruleset says *Doesn't work with this TumThai version*, it needs an update from its developers; until then it can't be played.

### On phones and tablets {id=touch}

Custom rulesets are made by their developers for PC first, and **most aren't designed for touchscreens**. On a phone or tablet, some can't be played properly by touch, some controls may be missing or awkward, and some may not work at all. This comes from how each ruleset is made, so only the ruleset's developers can add touch support.

- **sentakki** is made for touch and is the best one to start with on mobile (alongside [osu!droid](/wiki/osu!droid)).
- **osu!space** includes **Relative** and **Absolute** touch input modes and a touch sensitivity slider under **Settings → osu!space** (alongside **Approach Rate** and **Spawn Distance** sliders for note scroll speed, which you can also adjust mid-game with **F3** / **F4**).
- **osu!fps, FPSosu!, Tau, bosu, touhosu and keybosu!** need a mouse and/or physical keyboard. They may load on a phone or tablet, but expect them to be hard or impossible to play without plugging in a mouse or keyboard.

## Multiplayer, playlists, spectating and profiles {id=online}

- **Multiplayer & Playlists:** all 13 ranked custom rulesets can be played in realtime **Multiplayer** rooms and **Playlists** (including custom mod settings) on any online `osu!standard` beatmap, and ranked plays submit scores and award pp. *(Locally imported maps that don't exist online — such as `.sspm` files imported into osu!space — can only be played solo offline.)*
- **Spectating & replays:** you can watch other players live and download `.osr` replays inside TumThai. *(Note: **keybosu!** records local `.osr` replays, though its 26-key input isn't carried over live spectator streams; **Sandbox** minigames don't record replays.)*
- **Default profile mode & Recent Activity:** you can pick any ranked custom ruleset as your **default game mode** in website **Account Settings** (both the website and TumThai will open your profile on that mode automatically). Top rank milestones also appear in your profile's **Recent Activity** feed, and new `#1` plays are announced in `#announce`!

## Scores and rankings {id=scores}

- **pp for custom rulesets:** custom rulesets award **star ratings and performance points (pp)** worked out by **[Pla-ra v2](https://github.com/somtum-fun/plara)**, our calculator for rulesets that don't have a server pp system of their own. Pla-ra runs both inside TumThai (including the Song Select `[pp]` badge and interactive **pp calculator** in the **Details** tab, live gameplay pp, and results-screen pp) and on the server.
- **Rankings:** the [custom ruleset rankings](/rankings/rulesets) sort by **pp** by default — your best pp on each ranked map, weighted just like osu! (your top play counts 100%, the next 95%, then 90.25%, and so on). You can toggle any ruleset's ranking page between **pp** and **ranked score** (your best score on each ranked map, added up). Each ruleset has global, country and top plays rankings, plus Relax and Autopilot boards when the ruleset supports those mods.
- **Score-only rulesets:** non-rhythm sandboxes like **Sandbox** (and any ruleset staff set to score-only) don't award pp; their rankings sort by ranked score.
- **Pla-ra is evolving:** expect star ratings and pp numbers to shift as profiles are tuned. Whenever Pla-ra updates, every play is recalculated automatically.
- **Map leaderboards** stay sorted by score, with your play's pp shown alongside it.
- **Which plays count:** a passed play on a map with a leaderboard (ranked, approved, qualified or loved; pp is awarded on ranked and approved maps). Autoplay, Cinema, unreviewed fun mods and a ruleset's own auto-play mod don't give pp. **No Fail** counts, with a small 2% penalty per miss (capped at 10%).

### How Pla-ra v2 works {id=pla-ra}

Rulesets with a real difficulty calculator of their own (`Tau`, `soyokaze`, `osu!fps` and `FPSosu!`) keep their own star ratings; the others are rated by Pla-ra's timing model (density, stamina and rhythm changes on the converted beatmap, calibrated to osu!'s star scale). Standard rhythm rulesets then follow Pla-ra's core curve:

```
pp = 1.2 · stars³ · accuracy⁵ · (1 − misses/notes)⁴ · length · mods
```

- **Standard rhythm rulesets:** misses count as a share of the converted map's judged notes (`(1 − misses/notes)⁴`), so missing 10% of the notes keeps about two thirds (`0.9⁴ ≈ 66%`) of the pp regardless of map length, while longer maps gain a modest length bonus and maps under 50 notes scale down proportionally.
- **Bullet-hell / dodging rulesets (`touhosu`, `bosu` — Pla-ra v2):** because dodging thousands of projectiles is fundamentally different from tapping notes, `Pla-ra v2` scales speed-mod timing by `√rate` instead of full `rate`, applies a direct **3% penalty per hit taken (`0.97^hits`)**, and caps the length bonus at **2,000 notes** so high-rate No Fail runs with heavy hits cannot out-earn clean passes.
- **Server-side verification (`Pla-ra v2`):** the server verifies the beatmap `.osu` MD5 checksum, checks that passed plays have complete judgement counts, and recomputes accuracy with each ruleset's own `ScoreProcessor` (including ranked `No Fail` support on `sentakki`, while `Sandbox` remains score-ranked only).
- **No play-count bonus**, unlike standard osu!.
- Pla-ra is open source, including every ruleset's mod multipliers and calibration details: [github.com/somtum-fun/plara](https://github.com/somtum-fun/plara).

## What isn't supported {id=not-supported}

- **Replay video renders:** score pages and `/render` on Discord can't turn custom-ruleset replays into videos (watch replays inside TumThai instead).
- **Tournament client (`osu.Game.Tournament`):** tournaments still use the `osu!(stable)` tournament client IPC.
- **Medals.**
- **Somtum Client (`osu!(stable)`) and the 2008–2015 legacy clients.**

## See also {id=see-also}

- [osu!droid](/wiki/osu!droid)
- [Performance points](/wiki/Performance_points)
- [Open source](/wiki/Open_source)
- [rulesets.info](https://rulesets.info/), where these rulesets come from
