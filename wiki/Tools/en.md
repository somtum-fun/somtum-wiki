# Tools

somtum.fun keeps its own versions of a few popular osu! tools. They work with **Somtum.Client** (our osu!stable client) as well as osu!stable, and they show **the same pp as somtum.fun**, Relax and Autopilot included, because they use our own pp code (somtum-pp).

| Tool | What it does | Download |
| :-- | :-- | :-- |
| **tosu** | Reads the game while you play, for stream overlays and the in-game overlay | [GitHub](https://github.com/somtum-fun/tosu/releases) |
| **gosumemory** | The same idea as tosu, older and lighter | [GitHub](https://github.com/somtum-fun/gosumemory/releases) |
| **danser** | Turns a replay into a video, with somtum.fun's pp and leaderboards | [GitHub](https://github.com/somtum-fun/danser-go/releases) |

Use these versions with somtum.fun. Other builds of tosu or gosumemory can't find Somtum.Client, show the wrong pp, and **may not be allowed by our anti-cheat** while you play.

## tosu {id=tosu}

1. Download `tosu-windows` (Windows) or `tosu-linux` (Linux) from the [releases page](https://github.com/somtum-fun/tosu/releases) and unzip it into a folder of its own.
2. Start **tosu** and leave it running, then start the game.
3. Open <http://127.0.0.1:24050> in your browser to pick and set up overlays. In OBS, add an overlay as a **Browser source** with its link.

For the **in-game overlay** on Windows, also download `tosu-overlay` and unzip it into the same folder.

tosu updates itself from our releases.

## gosumemory {id=gosumemory}

1. Download the zip for your system from the [releases page](https://github.com/somtum-fun/gosumemory/releases): `windows_amd64` for almost every Windows PC (`windows_386` for 32-bit Windows), or `linux_amd64`.
2. Unzip it into a folder of its own (keep the `static` folder next to gosumemory: it holds the overlays) and start **gosumemory**, then the game.
3. Overlays are at <http://127.0.0.1:24050>.

If you have **two games open** (for example for a tournament), gosumemory reads both. To read only one, start gosumemory with `GOSUMEMORY_PID` set to that game's process id.

gosumemory updates itself from our releases.

> tosu and gosumemory use the same port (24050), so run **one of them** at a time.

### On Linux {id=linux}

The game runs under Wine, and Linux only lets a program read another program's memory when it's allowed to. If tosu or gosumemory can't see the game, start it with `sudo`, or allow it for this session with `sudo sysctl kernel.yama.ptrace_scope=0`.

## danser {id=danser}

1. Download `danser-…-win.zip` (Windows) or `danser-…-linux.zip` (Linux) from the [releases page](https://github.com/somtum-fun/danser-go/releases) and unzip it.
2. Start **danser**, pick a replay, and render it.

danser counts pp the way somtum.fun does and talks to **somtum.fun** by default (avatars, leaderboards, links). In its settings you can switch the server to **blueskychan.dev** (our test server) or **ppy.sh**.

You can also have a play turned into a video for you: press **Render replay** on a score's page, or use **/render** on our [Discord](https://discord.gg/U6Ztb3mRyz).

## For developers {id=developers}

**[somtum-pp](https://github.com/somtum-fun/somtum-pp)** is the pp code these tools share: the same rules as the somtum.fun server, for every mode and for Relax and Autopilot. It's a Rust library, and also builds for C, Go and JavaScript (WebAssembly).

All of these are open source. Report a problem with one of them on its GitHub page, or tell us on [Discord](https://discord.gg/U6Ztb3mRyz).
