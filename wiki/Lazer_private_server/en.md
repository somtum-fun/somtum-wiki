# Playing osu!lazer on a private server

somtum.fun is a free osu! private server with full lazer support, open to players worldwide. You play lazer here with **TumThai** or **TumThai!Next**, our versions of osu!lazer, and your lazer scores share one leaderboard with [Somtum Client](/wiki/Stable_client) (`osu!(stable)`) and our [2008–2015 legacy clients](/wiki/Old_clients).

## What works {id=what-works}

- **Ranked play, pp, and Song Select pp calculator:** lazer plays get pp from osu!'s own score processor, as on osu.ppy.sh (including Classic `CL`), and Song Select includes a live `[pp]` badge next to the Star Rating plus an interactive **pp calculator** card in the **Details** tab. See [Performance points](/wiki/Performance_points).
- **Multiplayer, spectating and chat** with every somtum.fun player — including spectating `osu!(stable)` players from TumThai (**Settings → Online → Show osu!(stable) players**) and the other way round *(note: watching `osu!(stable)` players from lazer only works on TomYum-based servers such as somtum.fun)*.
- **Replays**, on score pages and in the game, plus **Spotlight**, **Torii-style**, **Rev 11** and **`osu!stable`** results screens and an **osu!(stable) theme** — all selectable during **First-Run Setup** (or anytime via **Settings → General → Run setup wizard…**).
- **Relax and Autopilot**, with their own pp and rankings. See [Relax and Autopilot](/wiki/Relax_and_Autopilot).
- **[osu!droid](/wiki/osu!droid)** (`DR`), ranked touch play on phones and tablets with its own leaderboards and rankings.
- **[Custom rulesets](/wiki/Custom_rulesets)** such as sentakki, Tau, Rush!, keybosu! and osu!space, with star ratings and pp via [Pla-ra](https://github.com/somtum-fun/plara).
- **[Daily challenge](/wiki/Daily_challenge)** rooms.

![Settings -> Online -> Show osu!(stable) players (experimental) in TumThai!Next](img/stable-spectate-setting.jpg "Turn on Show osu!(stable) players in Settings → Online to see and spectate stable players from TumThai (TomYum-based servers only)")

## Getting started {id=getting-started}

1. Download **TumThai** or **TumThai!Next** from the [download page](/home/download) (Windows, Linux, macOS, Android, plus an unsigned **TumThai** `.ipa` for iOS & iPadOS). On Windows and Linux, the **Somtum Launcher** can install and update either stream for you. On macOS, see the [macOS quarantine workaround](/wiki/Lazer_private_server/Platforms#macos); on iPhone or iPad, see [sideloading on iOS & iPadOS](/wiki/Lazer_private_server/Platforms#ios).
2. Start TumThai and create your account in the game (not on the website), or sign in if you already play here. Having trouble registering? Check [Can't create an account?](/wiki/Help_centre#registration).
3. Play! TumThai updates itself whenever a new build comes out.

Coming from `osu!(stable)`? See [Upgrading to lazer](/wiki/Help_centre/Upgrading_to_lazer). Already play `osu!lazer` or a lazer fork? Read the section below before touching your data folder!

## Sharing beatmaps and skins with `osu!lazer` & forks {id=sync}

If you already play stock **`osu!lazer`** — or a lazer fork such as **`Morasooma`**, **`osu!(tachyon)`**, **`Torii`** or **`g0v0`** (including Linux Flatpak/Snap installs or a custom folder) — TumThai can sync your beatmaps, skins and collections directly from it.

Open **Settings → Maintenance → osu!lazer & forks** (or pick **Share with osu!lazer or forks** during First-Run Setup). If you have more than one lazer client installed, use the dropdown to pick which client to sync from — TumThai can read it even when that fork uses a newer or custom Realm database schema.

![Sharing beatmaps and skins with g0v0 in First-Run Setup](img/firstrun-lazer-share.jpg "Automatic osu!lazer and fork detection in First-Run Setup")

### Why you must use Sync — NOT "Change folder location" {id=sync-vs-folder}

- **Share / Sync (`osu!lazer & forks` — the right way):** TumThai only *reads* the other client's database and reads beatmap/skin files from its `files/` store without ever modifying its `client.realm`. Both clients stay healthy, independent, and safe to update at their own pace.
- **Pointing "Change folder location" at `osu!lazer`'s or a fork's folder (do not do this):** sharing a single live data folder between two different lazer clients or forks **corrupts or locks out databases**. Every client migrates `client.realm` one-way to its own schema version — for example, opening the same folder in Tachyon, Torii, and stock lazer upgrades `client.realm` so the other client can no longer open it or loses beatmaps. That's why TumThai refuses to set an `osu!lazer` or fork folder as its own data location. Keep TumThai in its own folder and use **osu!lazer & forks** sync instead!

## Why TumThai and not stock osu!lazer? {id=why-tumthai}

Official `osu!lazer` only connects to `osu.ppy.sh`. TumThai (and approved Partner Clients with built-in somtum.fun support, such as **Morasooma** for standard modes + Relax/Autopilot) is set up for somtum.fun and verified by our server-streamed anti-cheat so your scores count. Custom rulesets and `osu!droid` (`DR`) are exclusive to TumThai and TumThai!Next. You can still point other unverified lazer clients here for chat or multiplayer (see [Connecting with another lazer client](/wiki/FAQ#other-lazer-clients)), but their scores won't submit.

TumThai comes in two streams: **TumThai** (steady, follows official lazer releases on `.NET 10`) and **TumThai!Next** (tracks newest lazer master on `.NET 11`, with our performance presets, 5-second benchmark, render scaling and mobile heat tuning). Compare them on [TumThai and TumThai!Next](/wiki/TumThai_and_TumThai!Next).

## Connecting TumThai to another private server {id=external-server}

If you host your own [TomYum](https://github.com/somtum-fun/TomYum-OSS) server or want to try another `osu!lazer` private server, open **Settings → Server → Connection**, turn on **Enable connecting external server (non-somtum.fun)**, and save a custom server profile (`osu.ppy.sh` stays blocked). You can switch back to `Default (somtum.fun)` at any time.

> **Note on other private servers:** logging into another `osu!` private server (such as `g0v0`, `Torii`, and others) through TumThai may disable score submission or lack server-specific features, because each private server has its own client and anti-cheat requirements. If you want your scores to submit on another private server, check that server's own website for its official client. Also note that **Show osu!(stable) players** only works on TomYum-based servers like somtum.fun.

![Settings -> Server -> Connection -> Enable connecting external server in TumThai!Next](img/external-server-profile.jpg "Saving an external private server profile in Settings → Server → Connection")

## More {id=more}

- [TumThai and TumThai!Next](/wiki/TumThai_and_TumThai!Next)
- [TumThai on every platform (macOS, iOS / iPadOS, Android, Linux)](/wiki/Lazer_private_server/Platforms)
- [osu!droid](/wiki/osu!droid)
- [Custom rulesets](/wiki/Custom_rulesets)
- [Tools (tosu stream overlays)](/wiki/Tools)
- [FAQ](/wiki/FAQ)
- [Our Discord](https://discord.gg/U6Ztb3mRyz)

somtum.fun is fan-run and not affiliated with ppy Pty Ltd.
