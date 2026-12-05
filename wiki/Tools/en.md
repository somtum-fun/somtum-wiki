# Tools

somtum.fun keeps its own builds of popular osu! tools, published directly on our **GitHub Releases**. They recognize our clients and show **the exact pp you get on somtum.fun** — vanilla, Relax and Autopilot included — because they share our server's pp library ([somtum-pp](https://github.com/somtum-fun/somtum-pp)).

| Tool | Works with | What it does | Download |
| :-- | :-- | :-- | :-- |
| ![tosu](img/tosu.png) **tosu** | Somtum Client (`osu!(stable)`), TumThai, TumThai!Next | Reads the game while you play, for stream overlays and the in-game overlay | [GitHub Releases](https://github.com/somtum-fun/tosu/releases) |
| ![gosumemory](img/gosumemory.png) **gosumemory** | Somtum Client (`osu!(stable)`) | Lighter, older memory reader for stream overlays | [GitHub Releases](https://github.com/somtum-fun/gosumemory/releases) |
| ![danser](img/danser.png) **danser** | `osu!(stable)` / Somtum Client replays | Turns an osu!standard replay into a video, with somtum.fun's pp and leaderboards | [GitHub Releases](https://github.com/somtum-fun/danser-go/releases) |

Use these builds when playing on somtum.fun. Upstream builds of tosu or gosumemory don't recognize Somtum Client or TumThai, calculate the wrong pp for Relax and Autopilot, and **aren't whitelisted by our anti-cheat** while you play.

## tosu {id=tosu}

From `v4.26.3-somtum.3` onwards, our build of **tosu** supports both **Somtum Client** (`osu!(stable)`) and **TumThai / TumThai!Next**.

1. Download `tosu-windows` (Windows) or `tosu-linux` (Linux) from [GitHub Releases](https://github.com/somtum-fun/tosu/releases) and unzip it into its own folder.
2. Start **tosu** and leave it running, then start Somtum Client or TumThai.
3. Open <http://127.0.0.1:24050> in your browser to pick and set up overlays. In OBS, add an overlay as a **Browser source** using its URL.

<!-- TODO(owner-image): Screenshot of tosu dashboard at 127.0.0.1:24050 or an in-game overlay running in Somtum Client / TumThai -->

For the **in-game overlay** on Windows, you can install it from tosu's dashboard (which pulls from our GitHub Releases) or unzip `tosu-overlay` into the same folder.

tosu updates itself automatically from our GitHub Releases.

## gosumemory {id=gosumemory}

**gosumemory** works with **Somtum Client** (`osu!(stable)`). If you play on TumThai or TumThai!Next, use [tosu](#tosu) instead.

1. Download the zip for your system from [GitHub Releases](https://github.com/somtum-fun/gosumemory/releases): `windows_amd64` for almost every Windows PC (`windows_386` for 32-bit Windows), or `linux_amd64`.
2. Unzip it into its own folder (keep the `static` folder next to `gosumemory` — it holds the overlays) and start **gosumemory**, then start Somtum Client.
3. Overlays are at <http://127.0.0.1:24050>.

If you have **two games open** (for example during a tournament), gosumemory reads both. To read only one, start gosumemory with `GOSUMEMORY_PID` set to that game's process ID.

gosumemory updates itself automatically from our GitHub Releases.

> tosu and gosumemory both listen on port `24050`, so run **only one of them** at a time.

### On Linux {id=linux}

Linux only lets one program read another program's memory when `ptrace` is allowed. If tosu or gosumemory can't attach to Somtum Client (under Wine) or TumThai, start the reader with `sudo`, or allow it for your current boot session with:

```sh
sudo sysctl kernel.yama.ptrace_scope=0
```

## danser {id=danser}

1. Download `danser-…-win.zip` (Windows) or `danser-…-linux.zip` (Linux) from [GitHub Releases](https://github.com/somtum-fun/danser-go/releases) and unzip it.
2. Start **danser**, pick a replay, and render or watch it.

danser calculates pp the way somtum.fun does and talks to **somtum.fun** by default (avatars, leaderboards, links). In its settings you can switch the server to **blueskychan.dev** (our test server) or **ppy.sh**.

Want a replay video without running danser yourself? Press **Render replay** on a score's page on the website, or use **/render** with our bot on [Discord](https://discord.gg/U6Ztb3mRyz) (note: custom rulesets and [osu!droid](/wiki/osu!droid) replays can't be rendered to video).

## For developers {id=developers}

**[somtum-pp](https://github.com/somtum-fun/somtum-pp)** is the pp library these tools share: the same rules as the somtum.fun server for every standard mode and for Relax and Autopilot. It's written in Rust and builds for C, Go and JavaScript (WebAssembly).

All of these projects are open source — see [Open source](/wiki/Open_source) for the full list. Report a bug on a tool's GitHub page, or tell us on [Discord](https://discord.gg/U6Ztb3mRyz).
