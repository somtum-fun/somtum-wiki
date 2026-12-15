# TumThai and TumThai!Next

**TumThai** and **TumThai!Next** are somtum.fun's osu!lazer clients. Both use the same account, beatmap leaderboards, pp and rankings — the difference is how often they update and how early they get new engine work.

You can install either one (or switch between them) in the **Somtum Launcher** on Windows and Linux, from the [download page](/home/download) on macOS, Android, and iOS / iPadOS (unsigned **TumThai** `.ipa`), or inside the game under **Settings → General → Updates → Release stream**.

## Side-by-side comparison {id=comparison}

| | **TumThai** | **TumThai!Next** |
| :-- | :-- | :-- |
| **Follows** | Official `osu!lazer` releases | Newest `osu!lazer` code (`master`) + our engine branch |
| **Runtime** | .NET 10 | **.NET 11** |
| **Update pace** | Steady — roughly when `osu!lazer` puts out a release | Frequent — gets new features and fixes as soon as they land |
| **Stability** | The safe default | Experimental features first; slightly higher chance of small bugs |
| **Performance features** | Standard lazer settings & potato mode | **First-run 5s benchmark**, presets (*High → Extreme Potato*), separate menu/gameplay render scale & frame caps, Veldrid/FBO optimizations, Android thermal tuning |
| **osu!(stable) theme** | Yes | Yes |
| **Results screens** | `osu!lazer`, `osu!stable`, **Spotlight**, **Torii-style** and **Rev 11** (`Automatic` default) | `osu!lazer`, `osu!stable`, **Spotlight**, **Torii-style** and **Rev 11** (`Automatic` default) |
| **osu!droid & custom rulesets** | Yes (PC, Mac, Android, iOS & iPadOS) | Yes (PC, Mac & Android) |
| **Lazer & fork sync** | Yes (`osu!lazer`, Tachyon, Torii, g0v0, …) | Yes (`osu!lazer`, Tachyon, Torii, g0v0, …) |
| **Spectating `osu!(stable)` players** | Yes (TomYum servers like somtum.fun) | Yes (TomYum servers like somtum.fun) |
| **Platforms** | Windows, Linux, macOS (Apple Silicon & Intel), Android, **iOS & iPadOS** (unsigned `.ipa`) | Windows, Linux, macOS (Apple Silicon & Intel), Android |

## Which one should I pick? {id=which-one}

- **Pick TumThai** if you want a steady, predictable client where everything works out of the box without frequent updates.
- **Pick TumThai!Next** if you play on a phone, laptop or high-refresh monitor and want the extra FPS and battery/heat controls, or if you enjoy trying new features early and don't mind reporting an occasional bug.

## What's special in TumThai!Next? {id=next-perf}

TumThai!Next runs on **.NET 11** and our custom [tumthai-framework](https://github.com/somtum-fun/tumthai-framework) branch (with performance work by **::blueskychan_::{ user=2 }**, **::lily::{ user=10 }** and contributors), focused on keeping gameplay input and frame pacing fast while cutting heat and GPU load outside gameplay:

- **First-run 5-second benchmark & presets:** on first launch (and in **Settings → Graphics**), TumThai!Next checks your hardware, offers an optional 5-second benchmark, and suggests a preset (**High**, **Balanced**, **Battery**, **Potato** or **Extreme Potato**) — customize any individual setting whenever you want.
- **Separate menu and gameplay controls:** cap menu FPS (for example 60 Hz in song select, uncapped the instant you enter gameplay) and scale menu and gameplay rendering independently (50%–100%, with zero FBO overhead at 100%).
- **Rendering & song-select optimizations:** Veldrid pipeline and batch caching, faster FBO blur and texture uploads, reduced stutter when scrolling or switching beatmaps, and progressive profile loading.
- **Mobile & laptop heat awareness:** on Android (and battery-powered devices), TumThai!Next steps down menu frame rate and render scale if the device gets hot, without capping gameplay FPS — reaching 350–400+ FPS in potato mode on modern phones.

![Running the 5-second live benchmark in TumThai!Next First-Run Setup](img/firstrun-benchmark.jpg "The 5-second live benchmark in First-Run Setup")

![Previewing all results screen styles in First-Run Setup](img/firstrun-results.jpg "Choosing between Automatic, osu!lazer, Torii-style, osu!stable, Spotlight, and Rev 11 in First-Run Setup")

![The Spotlight results screen in TumThai!Next](img/results-spotlight.jpg "Spotlight results screen")

![The Torii-style results screen in TumThai!Next](img/results-torii.jpg "Torii-style (score ring) results screen")

![The Rev 11 results screen in TumThai!Next](img/results-rev11.jpg "Rev 11 results screen")

## Sharing beatmaps and skins {id=sharing}

Already have beatmaps and skins in official `osu!lazer` or a lazer fork like `osu!(tachyon)`, `Torii` or `g0v0`? Open **Settings → Maintenance → osu!lazer & forks** to sync them safely without touching the other client's database.

> **Don't point "Change folder location" at another client's folder.** Different lazer versions and forks upgrade `client.realm` to incompatible database versions, which breaks the other client. Keep TumThai in its own folder and use **osu!lazer & forks** sync instead — see [Sharing beatmaps and skins with osu!lazer & forks](/wiki/Lazer_private_server#sync).

## If TumThai!Next acts up {id=troubleshooting}

Because TumThai!Next moves fast, a new build can occasionally misbehave on a specific GPU or phone. If you hit a crash or graphical glitch, switch back to **TumThai** in Somtum Launcher (or **Settings → General → Updates**) and [send us a bug report](/wiki/Help_centre/Reporting_a_bug) with your logs.

## See also {id=see-also}

- [Playing osu!lazer on a private server](/wiki/Lazer_private_server)
- [TumThai on every platform (macOS, iOS / iPadOS, Android, Linux)](/wiki/Lazer_private_server/Platforms)
- [osu!droid](/wiki/osu!droid)
- [Custom rulesets](/wiki/Custom_rulesets)
