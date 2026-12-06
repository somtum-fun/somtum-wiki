# Tournament client

The tournament client shows every player in a multiplayer match side by side for tournament streams. You can stream matches on somtum.fun with either **TumThai** (`osu!lazer`) or **Somtum Client** (`osu!(stable)`) — both connect to somtum.fun out of the box with no proxy or Fiddler setup needed.

## Permissions & referees {id=permissions}

To follow a multiplayer room from a tournament client, the account signed into the tournament client must be one of:

- Added to the room as a **referee** (`!mp addref <username>` in-game or over IRC),
- The room's **host** or one of the players in the room, or
- A member of the **Tournament Committee (`TC`)** or **staff**.

Need the `TC` badge for an event you're organising? Ask staff in our [Discord](https://discord.gg/U6Ztb3mRyz).

## TumThai (`osu!lazer`) {id=tumthai}

TumThai's built-in tournament client works on somtum.fun out of the box. Start TumThai (or TumThai!Next) with `--tournament`:

```sh
tumthai.exe --tournament
```

On Windows, you can create a shortcut to `tumthai.exe` and add ` --tournament` at the end of its **Target** field. Usage, bracket setup (`bracket.json`), and scene controls follow [osu!'s tournament client guide](https://osu.ppy.sh/wiki/osu!_tournament_client).

## Somtum Client (`osu!(stable)`) {id=osu-stable}

Because **[Somtum Client](/wiki/Stable_client)** (`somtum-stable.exe`) is built directly for somtum.fun, both the tournament manager and every player window it spawns connect to somtum.fun automatically — **no `-devserver` flag and no Fiddler/proxy tools required**.

### 1. Choose your stream {id=stream}

Install **Somtum Client** from the **Stable** tab of the Somtum Launcher (or the [download page](/home/download)):

- **Stable** works great when pairing with **[tosu](/wiki/Tools#tosu)** (`v4.26.3-somtum.1+`) for stream overlays.
- **Cutting Edge** also writes `osu!`'s `ipc-state.txt`, `ipc-scores.txt`, and `ipc-channel.txt` files if your overlay reads text IPC files.

### 2. Sign in once with "Remember username" and "Remember password" {id=sign-in}

Before turning on tournament mode, launch **Somtum Client** normally once, sign in to your somtum.fun account with **Remember username** and **Remember password** ticked, and close the game. Every player window the tournament manager spawns logs in automatically with those saved credentials.

### 3. Create `tournament.cfg` in your `osu!` folder {id=setup}

Somtum Client reads `tournament.cfg` (and any `tournament/` skin elements) from your **shared `osu!` folder** — the same folder where your `Songs` and `Skins` live. Keeping it there means updating or reinstalling Somtum Client never overwrites your tournament setup.

Create `tournament.cfg` in your `osu!` folder (even an empty `tournament.cfg` enables tournament mode — see [osu!tourney Setup](https://osu.ppy.sh/wiki/en/osu!_tournament_client/osu!tourney/Setup) for all options), for example:

```ini
acronym = STC
TeamSize = 2
Height = 720
```

### 4. Launch the tournament client {id=start}

1. Start **Somtum Client** from the Somtum Launcher (or run `somtum-stable.exe` directly).
2. Because `tournament.cfg` is present, Somtum Client starts in tournament manager mode and spawns the player spectator windows (`somtum-stable.exe -spectateclient ...`), up to 16 windows per account.
3. Select or join your `#mp_<id>` match room once you've been added with `!mp addref`.

### Switching back to normal play {id=normal-play}

While `tournament.cfg` exists in your `osu!` folder, Somtum Client (and official `osu!`) always opens in tournament mode. When your stream is finished, rename `tournament.cfg` to `tournament.cfg.off` (or move it out of your `osu!` folder) to play normally again.

## Stream overlays {id=overlays}

Use somtum.fun's build of **[tosu](/wiki/Tools#tosu)** from our [Tools](/wiki/Tools) page — it detects both `somtum-stable.exe` (including multi-window tournament mode) and TumThai, and calculates somtum.fun's exact pp.

Still stuck? Ask on our [Discord](https://discord.gg/U6Ztb3mRyz).
