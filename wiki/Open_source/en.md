# Open source at somtum.fun

Almost everything that powers somtum.fun — from our osu!lazer client and rendering framework to our custom-ruleset pp calculator, streamer tools and server backend — is open source on **[github.com/somtum-fun](https://github.com/somtum-fun)**.

If you want to see how our pp formulas work, build a plugin, fix a bug, or run parts of the stack yourself, start here.

## Clients, framework & wiki {id=clients}

- **[Somtum Launcher](https://github.com/somtum-fun/somtum-launcher)** — cross-platform Rust launcher for Windows and Linux (also on [AUR](https://aur.archlinux.org/packages/somtum-launcher-bin) and NixOS Flakes) that installs and updates TumThai, TumThai!Next, osu!(stable) and 2008–2015 legacy clients.
- **[TumThai](https://github.com/somtum-fun/TumThai)** — our `osu!lazer` fork for somtum.fun: osu!(stable) interface theme, Spotlight and Rev 11 results screens, ranked [osu!droid](/wiki/osu!droid), [custom rulesets](/wiki/Custom_rulesets), `osu!lazer` & fork beatmap/skin sync, and cross-client spectating.
- **[tumthai-framework](https://github.com/somtum-fun/tumthai-framework)** — our `osu-framework` fork powering [TumThai!Next](/wiki/TumThai_and_TumThai!Next), with `.NET 11` support, independent menu/gameplay frame caps, zero-overhead FBO bypass, Veldrid & upload optimizations, and Android thermal awareness.
- **[somtum-wiki](https://github.com/somtum-fun/somtum-wiki)** — the markdown pages for this wiki and our rules. Spotted a typo or outdated step? Pull requests are welcome.

## Performance points & rulesets {id=pp}

- **[plara](https://github.com/somtum-fun/plara)** — star rating and pp calculator for custom osu!lazer rulesets (`sentakki`, `Rush!`, `Tau`, `Hishigata`, and more). The exact same library runs inside TumThai (for live stars, pp counter and results screen) and on the server.
- **[somtum-pp](https://github.com/somtum-fun/somtum-pp)** — somtum.fun's pp calculator for standard modes, Relax and Autopilot. Written in Rust with C ABI, Go and WebAssembly bindings so overlays, bots and web tools show the exact numbers our server awards.

## Streamers & replay tools {id=tools}

- **[tosu](https://github.com/somtum-fun/tosu)** — memory reader and stream/in-game overlay server updated to read both [Somtum Client](/wiki/Stable_client) (`osu!(stable)`) and TumThai / TumThai!Next, powered by `somtum-pp`.
- **[gosumemory](https://github.com/somtum-fun/gosumemory)** — lightweight `osu!(stable)` memory reader updated for Somtum Client and `somtum-pp`.
- **[danser-go](https://github.com/somtum-fun/danser-go)** — osu!standard replay visualizer and video renderer set up for somtum.fun's leaderboards and pp.

Setup guides for players are on the [Tools](/wiki/Tools) page.

## Server ecosystem, websites & plugins {id=server}

- **[TomYum-OSS](https://github.com/somtum-fun/TomYum-OSS)** & **[tomyum-docs](https://github.com/somtum-fun/tomyum-docs)** — our C# osu! server backend supporting both `osu!(stable)` and `osu!lazer` clients, with full developer docs.
- **[tomyum-spectator](https://github.com/somtum-fun/tomyum-spectator)** — real-time SignalR spectator, multiplayer and beatmap metadata service for lazer clients.
- **[osu-web](https://github.com/somtum-fun/osu-web)** & **[osu-web-tomyum](https://github.com/somtum-fun/osu-web-tomyum)** — the web frontend behind `osu.somtum.fun`. Our classic website at **[old.somtum.fun](https://old.somtum.fun)** (tailored for `osu!(stable)` and legacy clients) is built on **[Titanic!](https://github.com/osuTitanic/titanic)**'s `stern` frontend, adapted to work with somtum.fun's accounts, scores and beatmaps.
- **[tomyum-bpy-api](https://github.com/somtum-fun/tomyum-bpy-api)** — TomYum plugin providing a `bancho.py` v1-compatible API for Discord bots and external tools.
- **[tomyum-votes-plugins](https://github.com/somtum-fun/tomyum-votes-plugins)**, **[tomyum-example-plugins](https://github.com/somtum-fun/tomyum-example-plugins)** & **[tomyum-plugin-template](https://github.com/somtum-fun/tomyum-plugin-template)** — server-list vote rewards, example replay/pp-cap plugins, and a starter template for writing your own TomYum plugins.

## Archived & historical reference {id=archived}

As somtum.fun grew, we retired runtime injection in favor of standalone builds, and moved from older backends to TomYum. We keep our earlier repositories public so other developers can learn from them:

- **[hook](https://github.com/somtum-fun/hook)** — our retired dynamic client patcher, originally built on Titanic!'s hook. Even though [Somtum Client](/wiki/Stable_client) has replaced runtime patching on somtum.fun, we keep `hook` public as a clear code reference showing how our legacy and older stable clients handled beatmap conversion, Relax/Autopilot behaviour, and client-side hooks.
- **[somtum-patcher](https://github.com/somtum-fun/somtum-patcher)** & **[osu-patcher](https://github.com/somtum-fun/osu-patcher)** — earlier `osu!(stable)` patchers from before Somtum Client.
- **[Somtum-bot](https://github.com/somtum-fun/Somtum-bot)** — our earlier Node.js Discord bot.

## What isn't open source? {id=private}

Only our anti-cheat modules and server-side cheat/abuse checks stay private, for the obvious reason: publishing them would hand cheat authors a checklist. Everything else is open on [GitHub](https://github.com/somtum-fun).

## See also {id=see-also}

- [API (v2 and bancho.py)](/wiki/API)
- [Bot accounts](/wiki/Bot_account)
- [Tools](/wiki/Tools)
