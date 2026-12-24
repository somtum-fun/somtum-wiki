# Somtum Client (osu!(stable))

**Somtum Client** is our standalone build of osu!(stable) for somtum.fun, with our anti-cheat built right into the game. Your scores share one leaderboard with lazer ([TumThai](/wiki/Lazer_private_server)) and our [2008–2015 legacy clients](/wiki/Old_clients).

> **Somtum Patcher is retired.** Previously, playing osu!(stable) here meant starting normal osu! through an injector, which caused startup freezes and crashes on many PCs. Somtum Client replaces it completely: press **Play** and you're in. Because it's built for somtum.fun, it never modifies your official osu! install and can't connect to osu.ppy.sh or other servers.

It runs on Windows (needs **.NET Framework 4.7.2+**, already included on Windows 10 and 11) and on Linux through Wine.

## Install it {id=install}

There are two ways to get Somtum Client. Both install the same game.

- **Somtum Launcher (recommended, Windows & Linux):** download it from the [download page](/home/download), open the **Stable** tab, pick a stream and press **Install**. The launcher keeps Somtum Client up to date, and can also install [TumThai](/wiki/Lazer_private_server), [TumThai!Next](/wiki/TumThai_and_TumThai!Next) and our [2008–2015 legacy clients](/wiki/Old_clients) from the same window.
- **Standalone Windows installer:** download `somtum-stable-setup-stable40.exe` (Stable) or `somtum-stable-setup-cuttingedge.exe` (Cutting Edge) from the [download page](/home/download). Run it and pick one option:
  - **Yes, use my osu!**: reads your existing osu! folder so your songs, skins and settings are ready right away. Your official osu! folder is only read, never altered.
  - **No, start fresh**: if you don't have osu! installed, the installer fetches the base sound and skin assets into a clean folder.

By default it installs under `%LOCALAPPDATA%\somtum\<stream>` on Windows (or choose another folder during setup).

<!-- TODO(owner-image): Screenshot of Somtum Launcher's Stable tab showing Stable and Cutting Edge cards -->

## Stable or Cutting Edge? {id=streams}

Somtum Client comes in two streams, just like osu!(stable):

- **Stable:** tracks osu!'s main stable release. Pick this if you aren't sure.
- **Cutting Edge:** gets newer osu!(stable) changes first.

Each stream lives in its own folder, so you can keep both installed. Switch streams in the Somtum Launcher (or run the other stream's installer) — you can't switch streams inside osu!'s own Options menu because updates come from somtum.fun.

## On Linux (Wine & osu-winello) {id=linux}

On Linux, install the **Somtum Launcher** from the [download page](/home/download). It runs Somtum Client using either **osu-winello** (`osu-wine`) or **Somtum's Wine**, and automatically loads your `~/.local/share/osuconfig/configs/*.cfg` (`osu-winello` environment variables and launch arguments). You can open and edit your winello config straight from the launcher's **Settings** tab.

## Make your account {id=account}

Accounts are created **in the game**, not on the website: start Somtum Client, create your account on the sign-in screen, then use the same username and password on this website.

Running into a registration error (such as the 24-hour network limit, VPN block, or rejected email)? See [Can't create an account?](/wiki/Help_centre#registration).

## Classic website & `[TEAM]` tags on leaderboards {id=classic-and-teams}

- **Classic website (`old.somtum.fun`):** prefer the classic osu! web layout? Visit **[old.somtum.fun](https://old.somtum.fun)** (built on [Titanic!](https://osu.titanic.sh/)'s classic web frontend, adapted for somtum.fun's accounts, scores and beatmaps). It's made for `osu!(stable)` and legacy players, and our 2008–2015 clients open `old.somtum.fun` by default. Lazer-only features such as custom rulesets live on the main `osu.somtum.fun` website.

![The classic old.somtum.fun homepage showing news, online users graph, #osu chat and most played beatmaps](img/old-web.jpg "old.somtum.fun — the classic osu! web layout")

- **`[TEAM]` tags on in-game leaderboards:** if you want classic private-server style `[TEAM] username` tags to appear before names on `osu!(stable)` and legacy in-game leaderboards, turn on **show team tags before names on in-game leaderboards (osu!stable)** in your website [account settings](/home/account/edit).

![Account settings checkbox: show team tags before names on in-game leaderboards (osu!stable)](img/team-tag-setting.png "The team tag toggle in your website account settings")

![An osu!(stable) in-game leaderboard showing [DEV] blueskychan_ in 6th place](img/team-tag-leaderboard.jpg "Team tags on an osu!(stable) in-game leaderboard")

## Stream overlays and replay tools {id=tools}

Use our builds of **[tosu](/wiki/Tools#tosu)**, **[gosumemory](/wiki/Tools#gosumemory)** and **[danser](/wiki/Tools#danser)** — they recognize Somtum Client and show somtum.fun's exact vanilla, Relax and Autopilot pp. See [Tools](/wiki/Tools).

## Uninstall {id=uninstall}

- Press **Uninstall** next to the stream in **Somtum Launcher**, or uninstall **Somtum stable client** from **Windows Settings → Apps**.

Your songs, skins, replays and local scores are kept unless you tick the box to remove them. If Somtum Client pointed at your official osu! folder, that folder is never touched.

## Common problems {id=problems}

- **Windows Defender or another antivirus blocked or removed a game file (`osu!.exe` or the installer):** open **Windows Security → Virus & threat protection → Protection history**, restore the file, add an exclusion for `%LOCALAPPDATA%\somtum`, and start the game again (our anti-cheat streams directly in memory upon sign-in, so no `pkms.dll` file sits on disk). See [Antivirus warnings](/wiki/Help_centre/Common_problems#antivirus).
- **"Part of this app has been blocked" (Smart App Control):** see [Smart App Control](/wiki/Help_centre/Common_problems#smart-app-control).
- **".NET Framework 4.7.2" prompt:** install .NET Framework 4.8 from Microsoft (the launcher gives you a direct link) and try again.

## More {id=more}

- [Connecting osu!(stable) to a private server](/wiki/Stable_private_server)
- [Tools (tosu, gosumemory, danser)](/wiki/Tools)
- [Old clients (2008–2015)](/wiki/Old_clients)
- [Relax and Autopilot](/wiki/Relax_and_Autopilot)

somtum.fun is fan-run and not affiliated with ppy Pty Ltd.
