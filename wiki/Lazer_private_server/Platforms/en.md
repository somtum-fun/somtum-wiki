# TumThai on every platform

TumThai and TumThai!Next run on Windows, Linux, macOS (Apple Silicon and Intel) and Android, and every one of them plays on somtum.fun with the same account, the same leaderboards and the same pp.

## Is my platform fully supported? {id=fully-supported}

Yes. Whichever platform you play on, your scores are submitted, ranked and get pp like everyone else's.

Some TumThai builds come with extra components that run alongside the game. Not every build has them. If yours doesn't, **nothing changes for you**: you can sign in, play ranked, join multiplayer and spectate as usual. Your scores go through the same checks on our server that every score gets, on every platform.

## On a Mac: "TumThai is damaged and can't be opened" {id=macos}

TumThai runs on both **Apple Silicon** (M1 and newer) and **Intel** Macs. Pick the build for your Mac on the [download page](/home/download).

TumThai isn't signed with an Apple developer certificate (that costs money every year, and we'd rather spend it on the server). Because of that, the first time you open it, macOS says **"TumThai" is damaged and can't be opened** or **can't be opened because Apple cannot check it for malicious software**. It isn't damaged: macOS puts a quarantine flag on every app downloaded from a browser that Apple hasn't notarized.

One-time workaround to clear that flag:

1. Unzip the download and drag **TumThai** (or **TumThai!Next**) into **Applications**.
2. Open **Terminal** (Applications → Utilities).
3. Paste this command and press Return:
   ```sh
   xattr -cr /Applications/TumThai.app
   ```
   For TumThai!Next (keep the quotes around `!`):
   ```sh
   xattr -cr "/Applications/TumThai!Next.app"
   ```
4. Open TumThai as usual.

`xattr -cr` only clears the download flag on that single app; it doesn't turn off macOS security for anything else. Run it again if you download a new `.app` zip from the website.

### A note for Apple users (`macOS`, `iPhone`, `iPad`) {id=apple}

Right now, nobody on our dev team owns a Mac, iPhone or iPad, so we can't test Apple hardware hands-on as much as Windows, Linux and Android:

- **macOS:** builds run natively on Apple Silicon and Intel using the one-line `xattr -cr` workaround above.
- **iPhone / iPad (iOS / iPadOS):** requires sideloading an unofficial build.

If you play somtum.fun on any Apple device and run into a bug, crash or rendering quirk, please [report it to us](/wiki/Help_centre/Reporting_a_bug) — Apple fixes rely on player reports for now!

<!-- TODO(owner-image): macOS Gatekeeper dialog + Terminal showing xattr -cr /Applications/TumThai.app -->

## On Android {id=android}

Install the APK from the [download page](/home/download) for either TumThai or TumThai!Next. Both support [osu!droid](/wiki/osu!droid) and [custom rulesets](/wiki/Custom_rulesets), and TumThai!Next includes mobile performance presets, separate menu and gameplay render scaling, and thermal management for mid-range and older Android phones.

> **Workaround when upgrading from an older TumThai APK:** because our original Android APK signing key was lost, newer TumThai and TumThai!Next APKs are signed with a new key under the same package ID (`fun.somtum.tumthai`). If Android says *"App not installed as package conflicts with an existing package"*, you must **uninstall the old TumThai app once** before installing the new APK from the [download page](/home/download) (your account, online scores, pp, and favourites are safe on the server):
> - **To keep all beatmaps, skins, collections, and settings:** `osu!lazer` on Android has no bulk beatmap export button, and uninstalling deletes `Android/data/fun.somtum.tumthai/`. Before uninstalling, plug your phone into a PC via USB (**File transfer / MTP** mode — or on-phone via Android's built-in system **Files** app using *Files by Marc*, or **ZArchiver + Shizuku**), open `Android/data/fun.somtum.tumthai/files/`, and copy **`client.realm`**, the **`files/`** folder, and **`*.ini`** (`game.ini`, `input.ini`, etc. — skip `cache/` and `AuthNative.so`) somewhere safe. Uninstall the old app, install the new APK, launch it **once** (so Android creates the folder) and swipe it closed, then copy `client.realm`, `files/`, and `*.ini` back into `Android/data/fun.somtum.tumthai/files/`.
> - **To save only a custom skin on-phone (no PC):** in **Settings → Skin**, select your skin, tap **Export**, and **tap the `"Finished exporting..."` notification right away** to Share/Save the `.osk` into **Downloads** before uninstalling (files left inside `exports/` are wiped on uninstall).
>
> After this one-time reinstall, future updates will install over the top normally.

Scores aren't submitted while an **accessibility service** is turned on (auto-tappers use them). If one is active, TumThai shows its name on screen — turn that service off in Android's **Settings → Accessibility**, and score submission turns back on right away.

## On Linux {id=linux}

The **Somtum Launcher** installs and updates TumThai and TumThai!Next for you — using the AppImage when FUSE is available, or unpacking the tarball automatically on systems without FUSE (such as NixOS). You can also set a launch prefix (like `gamemoderun`) in the launcher's Settings.

## Keep TumThai as it came {id=as-it-came}

Install TumThai from the [download page](/home/download) or the Somtum Launcher, and let it update itself. Scores are only submitted from TumThai's own files: if game files were changed or replaced, the game tells you under "Score will not be submitted". Reinstalling TumThai fixes it.

## Can't connect? {id=cant-connect}

If TumThai says it couldn't verify its secure connection to somtum.fun, something on your computer is intercepting its traffic: usually an antivirus "HTTPS scanning" or "web shield" feature, a VPN or proxy app, or a debugging tool. Turn that feature off for TumThai (or add TumThai as an exception) and try again.

Still stuck? Ask in [our Discord](https://discord.gg/U6Ztb3mRyz).

## See also {id=see-also}

- [Playing osu!lazer on a private server](/wiki/Lazer_private_server)
- [TumThai and TumThai!Next](/wiki/TumThai_and_TumThai!Next)
- [osu!droid](/wiki/osu!droid)
- [FAQ](/wiki/FAQ)
