# TomYum (server)

**TomYum** is the custom server software that powers **[somtum.fun](https://osu.somtum.fun)**. Written in C# on .NET, it handles player authentication, presence, chat, multiplayer, spectating, score submission, performance points, and leaderboards across **osu!(stable)**, **2008–2015 legacy clients**, and **osu!lazer** ([TumThai & TumThai!Next](/wiki/TumThai_and_TumThai!Next)) using a single shared account and database.

An open-source distribution of the core server is published as **[TomYum-OSS](https://github.com/somtum-fun/TomYum-OSS)** with developer documentation at **[tomyum-docs](https://github.com/somtum-fun/tomyum-docs)**.

## What TomYum handles {id=responsibilities}

Like osu!'s official Bancho server, TomYum is the real-time backbone behind everything you see in-game and on the website:

- **Presence & chat:** online status, user panels, public channels (`#osu`, `#thai`, etc.), private messages, and bidirectional sync with web chat on `osu.somtum.fun` and `old.somtum.fun`, plus an IRC bridge for [bot accounts](/wiki/Bot_account) and IRC clients.
- **Multiplayer & spectating:** classic Bancho multiplayer lobbies and spectating for `osu!(stable)` and legacy builds, alongside SignalR-based rooms, playlists, daily challenges, and live spectating via **[tomyum-spectator](https://github.com/somtum-fun/tomyum-spectator)** for TumThai / osu!lazer — including cross-client spectating.
- **Score submission & rankings:** unified score processing for Classic/Vanilla, [Relax, and Autopilot](/wiki/Relax_and_Autopilot), as well as [osu!droid](/wiki/osu!droid) and [custom rulesets](/wiki/Custom_rulesets), updating global and country leaderboards in real time.
- **Performance points:** integrates **[somtum-pp](https://github.com/somtum-fun/somtum-pp)** (standard modes, Relax, Autopilot, including custom speed and Difficulty Adjust) and **[plara](https://github.com/somtum-fun/plara)** (custom lazer rulesets).
- **Beatmaps & mirrors:** beatmap metadata caching, direct downloads, and ranked/loved status managed through somtum.fun's [Beatmap ranking procedure](/wiki/Beatmap_ranking_procedure).
- **Medals & milestones:** automatic medal awarding across standard and Relax/Autopilot play, plus first-place notifications and Discord announcements.

## Supported clients {id=clients}

One somtum.fun account works across every client TomYum speaks to:

| Client | Protocol | Notes |
| --- | --- | --- |
| **[TumThai & TumThai!Next](/wiki/TumThai_and_TumThai!Next)** | osu! API v2 + SignalR (`tomyum-spectator`) | Modern osu!lazer fork (Windows, Linux, macOS, Android, iOS & iPadOS) with full Relax/AP, osu!droid, and custom rulesets. |
| **[Somtum Client](/wiki/Stable_client)** (`osu!(stable)`) | Classic Bancho binary protocol + `/web/*` | Standalone osu!(stable) client for Windows and Linux (via Wine / osu-winello). |
| **[2008–2015 legacy clients](/wiki/Old_clients)** | Legacy Bancho protocol revisions | Classic builds from 2008 through 2015, paired with [old.somtum.fun](https://old.somtum.fun). |

## Architecture & plugin system {id=architecture}

TomYum is designed as a modular .NET server backed by MariaDB/MySQL, Redis, and companion services:

- **Core server (`TomYum.Server`):** hosts the Bancho TCP/HTTP packet engine, legacy `/web/*` endpoints, IRC gateway, and score submission pipeline.
- **Lazer real-time service (`tomyum-spectator`):** SignalR hubs for osu!lazer spectator streams, multiplayer rooms, and metadata lookups.
- **Websites:** **[osu.somtum.fun](https://osu.somtum.fun)** (custom [osu-web](https://github.com/somtum-fun/osu-web) fork) and **[old.somtum.fun](https://old.somtum.fun)** (classic frontend based on Titanic!'s `stern`).
- **PP sidecars:** dedicated performance calculation services running `somtum-pp` and `plara`.
- **Plugin system:** TomYum loads modular `.NET` plugins at startup with isolated configuration and event hooks — powering features such as the **[bancho.py v1 compatibility API](https://github.com/somtum-fun/tomyum-bpy-api)**, the official **Discord bot**, vote rewards ([tomyum-votes-plugins](https://github.com/somtum-fun/tomyum-votes-plugins)), and custom community extensions. Developers can start from **[tomyum-plugin-template](https://github.com/somtum-fun/tomyum-plugin-template)**.

## History {id=history}

somtum.fun originally ran on older private-server stacks before moving to **TomYum**, built from scratch in C# so that `osu!(stable)`, 2008–2015 legacy builds, and `osu!lazer` could share one unified codebase, database, and leaderboard system instead of maintaining separate servers. See [History of somtum.fun](/wiki/History_of_somtum.fun) for the full timeline.

## Open source {id=open-source}

The server core, spectator service, pp calculators, website forks, and plugin SDK are all open source under **[github.com/somtum-fun](https://github.com/somtum-fun)**. Only server-side anti-cheat and abuse-prevention modules remain private. See [Open source at somtum.fun](/wiki/Open_source) for the full list of repositories.

## See also {id=see-also}

- [Open source at somtum.fun](/wiki/Open_source)
- [API (v2 and bancho.py)](/wiki/API)
- [History of somtum.fun](/wiki/History_of_somtum.fun)
- [TumThai and TumThai!Next](/wiki/TumThai_and_TumThai!Next)
- [Somtum Client (Stable)](/wiki/Stable_client)
- [Old clients](/wiki/Old_clients)
