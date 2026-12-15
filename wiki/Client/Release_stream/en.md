# Release streams

somtum.fun supports three client families across **five playable release streams**. Every stream signs in with the **same somtum.fun account** and submits scores to the **same beatmap leaderboards and rankings**.

On Windows and Linux, the **[Somtum Launcher](/home/download)** installs, updates and switches between all five streams from one window. On macOS, Android, and iOS / iPadOS (unsigned **TumThai** `.ipa`), grab **TumThai** or **TumThai!Next** straight from the [download page](/home/download).

## At a glance {id=comparison}

| Family | Stream | Follows | Runtime & platforms | Who it's for |
| :-- | :-- | :-- | :-- | :-- |
| **osu!lazer** | **[TumThai](#tumthai)** | Official `osu!lazer` releases | `.NET 10` — Windows, Linux, macOS, Android, iOS & iPadOS (`.ipa`) | Everyday lazer play: steady updates, custom rulesets, `osu!droid`, `osu!(stable)` theme |
| **osu!lazer** | **[TumThai!Next](#tumthai-next)** | `osu!lazer` `master` + our engine branch | **`.NET 11`** — Windows, Linux, macOS, Android | Extra FPS, 5s hardware benchmark & presets, render scale, mobile heat tuning, newest features first |
| **osu!(stable)** | **[Stable](#stable)** | `osu!` `stable40` | `.NET Framework 4.7.2+` — Windows, Linux (Wine) | Players who prefer classic `osu!(stable)` |
| **osu!(stable)** | **[Cutting Edge](#cutting-edge)** | `osu!` `cuttingedge` | `.NET Framework 4.7.2+` — Windows, Linux (Wine) | Newer `osu!(stable)` changes first, plus the tournament client |
| **Classic** | **[Legacy (2008–2015)](#legacy)** | 73 historical `osu!` builds (`b1700`–`b20151228.3`) | Windows, Linux (Wine, experimental) | Classic `osu!` nostalgia, old skins and UI (`old.somtum.fun` by default) |

Live player counts and the newest build on every stream are shown on the [changelog](/home/changelog).

<!-- TODO(owner-image): Screenshot of Somtum Launcher showing the sidebar tabs for TumThai, Stable and Legacy -->

---

## osu!lazer streams: TumThai & TumThai!Next {id=lazer}

Both lazer streams include Ranked Vanilla / Relax / Autopilot pp, **[osu!droid](/wiki/osu!droid)** (`DR`) on touchscreens, **[custom rulesets](/wiki/Custom_rulesets)** with [Pla-ra](https://github.com/somtum-fun/plara) pp, the **`osu!(stable)` theme**, **Spotlight** and **Rev 11** results screens, spectating `osu!(stable)` players, and safe beatmap/skin syncing from official `osu!lazer` or lazer forks (`osu!(tachyon)`, `Torii`, `g0v0`).

### TumThai {id=tumthai}

**TumThai** tracks official `osu!lazer` tagged releases on **.NET 10**. Updates land at a calm, predictable pace, making it the safe default if you want lazer to just work.

### TumThai!Next {id=tumthai-next}

**TumThai!Next** tracks `osu!lazer` `master` on **.NET 11** (including CoreCLR on Android) alongside our [tumthai-framework](https://github.com/somtum-fun/tumthai-framework) performance work:

- First-run **5-second device benchmark** and one-click presets (*High*, *Balanced*, *Battery*, *Potato*, *Extreme Potato*).
- Separate **menu and gameplay render scales** and menu FPS caps.
- Veldrid pipeline/batch caching, faster FBO blur and texture uploads, and Android thermal/battery throttling outside gameplay.

Because it updates frequently, there's a slightly higher chance of running into small visual or platform bugs — if one shows up, you can switch back to **TumThai** anytime.

See [TumThai and TumThai!Next](/wiki/TumThai_and_TumThai!Next) and [Playing osu!lazer on a private server](/wiki/Lazer_private_server) for the full breakdown.

---

## osu!(stable) streams: Somtum Client {id=somtum-client}

**Somtum Client** is our standalone patched `osu!(stable)` client (replacing the retired Somtum Patcher injector). Both streams share your existing `osu!` Songs and Skins without touching your official `osu!` installation, and update themselves in-game or through the Somtum Launcher.

### Stable {id=stable}

Follows osu!'s main `stable40` release line. Pick this if you want classic `osu!(stable)` without surprises.

### Cutting Edge {id=cutting-edge}

Gets upstream `osu!(stable)` experimental changes earlier and includes tournament client fixes. Each stream installs into its own folder (`%LOCALAPPDATA%\somtum\stable40` and `cuttingedge`), so you can keep both side by side and switch in the Somtum Launcher.

See [Somtum Client (osu!(stable))](/wiki/Stable_client) for setup, Linux `osu-winello` support, `[TEAM]` leaderboard tags, and [old.somtum.fun](https://old.somtum.fun).

---

## Classic builds: Legacy (2008–2015) {id=legacy}

In the **Legacy** tab of the Somtum Launcher, you can pick from **73 classic `osu!` builds** spanning 2008 to late 2015 (`b1700` up to `b20151228.3`), patched to play and submit scores on somtum.fun and set up to open our classic website ([old.somtum.fun](https://old.somtum.fun)) by default.

> **Linux note:** running 2008–2015 builds under Wine is experimental — some older DirectX / GDI+ builds need extra Wine tweaks compared to Somtum Client.

See [Old clients (2008–2015)](/wiki/Old_clients) for what each era supports.

---

## Switching streams {id=switching}

- **Somtum Launcher (Windows & Linux):** pick **TumThai** (toggle *TumThai* or *TumThai!Next*), **Stable** (toggle *Stable* or *Cutting Edge*), or **Legacy** (pick any build) in the sidebar and press **Play**.
- **Inside TumThai / TumThai!Next:** open **Settings → General → Updates → Release stream**.
- **Inside Somtum Client:** streams are chosen in the Somtum Launcher (or by running the other stream's standalone setup), since each stream lives in its own folder.

## See also {id=see-also}

- [Download](/home/download)
- [Changelog](/home/changelog)
- [TumThai and TumThai!Next](/wiki/TumThai_and_TumThai!Next)
- [Somtum Client (osu!(stable))](/wiki/Stable_client)
- [Old clients (2008–2015)](/wiki/Old_clients)
- [TumThai on every platform (macOS, iOS / iPadOS, Android, Linux)](/wiki/Lazer_private_server/Platforms)
