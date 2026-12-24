# Common problems

Quick fixes for the problems players run into most. For a message the game shows you, see [Error messages](/wiki/FAQ#errors). Still stuck, or did the game crash? [Report it](/wiki/Help_centre/Reporting_a_bug), with the logs.

## Somtum Client (`osu!(stable)`) {id=stable}

> **Still using Somtum Patcher?** Somtum Patcher is retired — install **[Somtum Client](/wiki/Stable_client)** from the **Somtum Launcher** (or the standalone installer on the [download page](/home/download)) to get rid of injector freezes and missing patcher features.

### Relax, Autopilot or the pp counter don't work {id=patcher-features}

If you were still launching stock `osu!` through the retired Somtum Patcher, switch to **[Somtum Client](/wiki/Stable_client)** (`Stable` or `Cutting Edge`) on the **Stable** tab of **Somtum Launcher**: Relax/Autopilot leaderboards and the live pp counter are built directly into Somtum Client so `osu!` updates no longer break them.

### `osu!(stable)` freezes, shows a black screen, or won't close after starting {id=patcher-freeze}

1. Close `osu!` from Task Manager (**Ctrl + Shift + Esc**, then **End task**).
2. If you were still using Somtum Patcher, install **[Somtum Client](/wiki/Stable_client)** from the **Somtum Launcher** or [download page](/home/download) — runtime DLL injection was the #1 cause of startup freezes, and Somtum Client runs without an injector.
3. Let Somtum Client or Somtum Launcher update to the latest build and launch again.
4. Still stuck? Tell us on [Discord](https://discord.gg/U6Ztb3mRyz) with your logs (**Settings → Export logs** in Somtum Launcher).

### My antivirus or Windows blocks a download, or removed a file {id=antivirus}

Our downloads aren't **code-signed**. Signing them would cost us upwards of 300€ a year, which is too much for a free community server. Without a signature, Windows and antiviruses don't know us, so they may warn about, block or quarantine the **Somtum Launcher**, **Somtum Client**, **TumThai's** installer or our **old clients** *(note: our anti-cheat itself streams directly into memory when you sign in, so there is no `pkms.dll` file on disk)*.

**"Windows protected your PC"** (SmartScreen) when you open a download: click **More info**, then **Run anyway**.

**"Part of this app has been blocked"** (Smart App Control): an exception won't help, see [Smart App Control](#smart-app-control).

**Your antivirus blocked or removed a file:** add an exception (a whitelist entry) for the folder, then download it again from the [download page](/home/download). In Windows Security:

1. Open **Windows Security**, then **Virus & threat protection**.
2. If it already removed the file: **Protection history**, pick the entry, then **Actions**, **Restore** (or **Allow on device**).
3. Under **Virus & threat protection settings**, click **Manage settings**, then **Exclusions**, **Add or remove exclusions**, **Add an exclusion**, **Folder**, and pick the folder: the Somtum Launcher's, Somtum Client's (`%LOCALAPPDATA%\somtum`), TumThai's or your old client's.

Other antiviruses (Avast, AVG, Kaspersky, Norton, Bitdefender, ...) have the same thing under a name like *Exceptions*, *Exclusions* or *Allowed list*. If yours still won't let it install, you can turn its real-time protection off just while you install, then turn it back on and add the exception.

Only do this for files from our [download page](/home/download) (dl.somtum.fun): we never send downloads through Discord DMs or other sites. If an antivirus deleted `osu!.exe` or another game file, restore it or reinstall from the Somtum Launcher.

### Windows says "Part of this app has been blocked" (Smart App Control) {id=smart-app-control}

![A Windows Security popup: "Part of this app has been blocked. Some features of somtum-launcher may not work because we can't confirm who published pkms_injector.exe that the app tried to load."](img/smart-app-control-blocked.png "Smart App Control blocking part of the Somtum Launcher")

Recent Windows security updates block apps that aren't code-signed by default, through a feature called **Smart App Control**. Ours [aren't signed](#antivirus), so this affects **every somtum build**: TumThai, Somtum Client, Somtum Launcher and the old clients. The file named in the popup can differ.

Smart App Control has no list of allowed apps, so an [antivirus exception](#antivirus) doesn't help here, and **Run anyway** doesn't appear. To play, you need to turn it off:

1. Click the Windows search bar, type **Smart App Control**, and open the first result. Or open **Windows Security**, then **App & browser control**, then **Smart App Control settings**.
2. Change it from **On** to **Off**.
3. Start the game again.

Smart App Control protects your whole PC, not just the game, so keep your other downloads to places you trust once it's off. On an up-to-date Windows you can usually turn it back on later from the same page, but on some PCs the option stays greyed out, and getting it back may take a Windows update or a reset of the PC.

**This may not work on a work or school PC**, or any other PC you don't own: the organisation that manages it may control this setting. If you can't change it there, ask whoever looks after that PC, or play on your own.

### ReShade or another shader tool {id=reshade}

They aren't allowed: they put their own `opengl32.dll`, `d3d9.dll` or `dxgi.dll` next to `osu!.exe`, the way some cheats load. Delete that file from your Somtum Client folder (see [Playing with Somtum Client](/wiki/FAQ#somtum-patcher)).

### Linux (Wine): osu! closes while starting {id=wine}

A first start under Wine can be slow. If you see "osu! did not finish starting within 10 seconds", just start it again: the second start is usually quick. See [the error message](/wiki/FAQ#error-patcher-start).

## TumThai {id=tumthai}

### My osu!lazer beatmaps and skins aren't there {id=tumthai-import}

TumThai keeps its own folder separate from osu!lazer's so neither client corrupts the other's database. Sync your beatmaps, skins and collections safely in **Settings → Maintenance → osu!lazer & forks** — see [Sharing beatmaps and skins with osu!lazer & forks](/wiki/Lazer_private_server#sync).

### A custom ruleset doesn't show up or won't start {id=custom-rulesets}

Custom rulesets are installed in TumThai's **Settings → General → Custom rulesets**, and are ready at once. If one says it can't load, press **Update** there (the server may have moved to a newer release of it), or **Remove** it and install it again. Only the rulesets listed there are ranked here.

### TumThai!Next {id=tumthai-next}

TumThai!Next is TumThai's faster, experimental stream. If it misbehaves (a black screen, "No usable renderer was found", stutters at very high frame rates), switch back to TumThai (on the Somtum Launcher's TumThai page, or **Settings → General → Updates → Release stream** if you installed it yourself), or pick another renderer in **Settings → Graphics**, and [tell us](/wiki/Help_centre/Reporting_a_bug) what happened.

### "Score will not be submitted" {id=tumthai-not-submitted}

Usually your TumThai is out of date: an installed TumThai updates itself, or download it again from the [download page](/home/download). The message says why underneath; see [Why didn't my score submit?](/wiki/FAQ#score-not-submitted).

## Old clients (2008 to 2015) {id=legacy}

### The old client won't start {id=legacy-start}

Old builds need **.NET Framework 3.5** (a few 2015 builds need .NET Framework 4). On Windows 10 and 11, turn it on in **Control Panel → Programs → Turn Windows features on or off → .NET Framework 3.5**. Make sure you're running the latest build from the **Somtum Launcher** or [download page](/home/download) (anti-cheat streams automatically in memory when you sign in).

## Accounts {id=accounts}

### Sign-up failed when creating an account {id=registration}

See [Can't create an account?](/wiki/Help_centre#registration) for fixes to the 24-hour network limit, VPN/proxy blocks, rejected email addresses, and username/password rules.

### "This is a new device" when logging in {id=new-device}

Confirm the device on [the verification page](/p/verify) (sign in to this website first), then log in again. See [the error message](/wiki/FAQ#error-new-device).
