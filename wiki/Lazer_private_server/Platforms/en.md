# TumThai on every platform

TumThai runs on Windows, Linux, macOS (Apple Silicon and Intel), Android, and iOS / iPadOS — and TumThai!Next runs on Windows, Linux, macOS and Android. Every one of them plays on somtum.fun with the same account, the same leaderboards and the same pp.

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
- **iPhone / iPad (iOS / iPadOS):** available as an unsigned **TumThai** `.ipa` on the [download page](/home/download) for sideloading (see [below](#ios)).

If you play somtum.fun on any Apple device and run into a bug, crash or rendering quirk, please [report it to us](/wiki/Help_centre/Reporting_a_bug) — Apple fixes rely on player reports for now!

<!-- TODO(owner-image): macOS Gatekeeper dialog + Terminal showing xattr -cr /Applications/TumThai.app -->

## On iPhone and iPad (iOS & iPadOS) {id=ios}

We publish an unsigned `.ipa` for the steady **TumThai** (`.NET 10`) stream on the [download page](/home/download) (`TumThai-<version>-ios-unsigned.ipa`). It supports both **[osu!droid (`DR`)](/wiki/osu!droid)** touch play and **[custom rulesets](/wiki/Custom_rulesets)**. *(TumThai!Next isn't built for iOS / iPadOS yet.)*

Because TumThai isn't on the App Store or signed with a paid Apple distribution certificate, you install the `.ipa` by **sideloading** it:

1. Download **`TumThai-<version>-ios-unsigned.ipa`** from the [download page](/home/download).
2. Sideload the `.ipa` using one of these tools:
   - **SideStore or AltStore (free Apple ID, 7-day refresh):** sign in with any free Apple ID to install TumThai. Free Apple ID certificates expire after **7 days**, so let SideStore (on-device over Wi-Fi) or AltStore (with AltServer on your PC or Mac) refresh the app before the 7 days are up — your beatmaps, skins and settings stay intact.
   - **Sideloadly (Windows / macOS):** connect your iPhone or iPad, drag `TumThai-<version>-ios-unsigned.ipa` into Sideloadly, and sign with a free or paid Apple ID (enable Sideloadly's automatic Wi-Fi refresh if you use a free 7-day Apple ID).
   - **TrollStore or a paid certificate signer:** if your device supports **TrollStore**, or you sign with a paid Apple Developer certificate / signing app (such as Feather, ESign or Scarlet), install the `.ipa` directly without the 7-day refresh limit.
3. **Turn on Developer Mode (iOS 16 and newer):** if you sideload with an Apple ID for the first time, iOS requires Developer Mode:
   - Open **Settings → Privacy & Security → Developer Mode** and toggle it **On**.
   - Restart your iPhone or iPad, then tap **Turn On** on the prompt after unlocking.
   - If iOS says *Untrusted Developer*, trust your Apple ID once under **Settings → General → VPN & Device Management**.
4. **Updating TumThai on iOS / iPadOS:** sideloaded iOS apps can't update themselves directly. When a new TumThai release comes out, grab the latest `TumThai-<version>-ios-unsigned.ipa` from the [download page](/home/download) and install it **over** your existing TumThai app with the same sideloader and Apple ID so your beatmaps, skins and settings are kept.

## On Android {id=android}

Install the APK from the [download page](/home/download) for either TumThai or TumThai!Next. Both support [osu!droid](/wiki/osu!droid) and [custom rulesets](/wiki/Custom_rulesets), and TumThai!Next includes mobile performance presets, separate menu and gameplay render scaling, and thermal management for mid-range and older Android phones.

### Workaround when upgrading from an older TumThai APK (one-time December 2026 key migration) {id=android-workaround}

This uninstall-and-reinstall workaround is a **one-time step for the December 2026 update only**, as we migrate to our permanent release signing key under the same package ID (`fun.somtum.tumthai`) after the original key was lost. Once you are on a build signed with the permanent key, future updates will install normally in-place without reinstalling unless an update fails or gets corrupted.

If Android says *"App not installed as package conflicts with an existing package"*, do a **clean one-time uninstall** before installing the new APK from the [download page](/home/download) (your account, online scores, pp, and favourites are safe on the server).

> **Important — don't use `adb shell pm uninstall -k` or Shizuku *"Keep app data"* (*Install with Options*):** `-k` leaves `/data/data/fun.somtum.tumthai` bound to the old signing certificate in Android's PackageManager, so installing the new APK will still fail with `INSTALL_FAILED_UPDATE_INCOMPATIBLE`. Instead, back up `/sdcard/Android/data/fun.somtum.tumthai/files/` (where TumThai keeps 100% of `client.realm`, beatmaps, skins, and settings) and run a normal full uninstall:

- **Option 1 — On-phone with `Shizuku` + `ZArchiver` (no PC, works on Android 13–16):**
  1. Start **Shizuku** (via **Developer options → Wireless debugging**), then open **ZArchiver → Settings → ROOT → Type of root access → Shizuku**.
  2. Copy **`client.realm`**, **`files/`**, and **`*.ini`** (skip `cache/` and `AuthNative.so`) out of `Android/data/fun.somtum.tumthai/files/` into **`Download/tumthai-backup/`** *(keep the backup outside `Android/data` — Android 13+ blocks renaming folders to `.bak` inside `Android/data`)*.
  3. Uninstall the old TumThai app normally (do **not** tick *"Keep app data"*), install the new APK, **open it once** so Android creates the new folder, and swipe it closed.
  4. Copy `client.realm`, `files/`, and `*.ini` back into `Android/data/fun.somtum.tumthai/files/`. *(You can also copy that same folder over a USB cable in `File transfer` / MTP mode.)*
- **Option 2 — From a PC with `adb` (much faster than USB MTP):**
  ```sh
  adb shell mkdir -p /sdcard/Download/tumthai-backup
  adb shell cp -rf /sdcard/Android/data/fun.somtum.tumthai/files/. /sdcard/Download/tumthai-backup/
  adb shell rm -rf /sdcard/Download/tumthai-backup/cache /sdcard/Download/tumthai-backup/AuthNative.so
  adb uninstall fun.somtum.tumthai
  adb install TumThai.apk
  adb shell monkey -p fun.somtum.tumthai 1 && sleep 5 && adb shell am force-stop fun.somtum.tumthai
  adb shell cp -rf /sdcard/Download/tumthai-backup/. /sdcard/Android/data/fun.somtum.tumthai/files/
  adb shell rm -rf /sdcard/Download/tumthai-backup
  ```
- **Option 3 — Save only a custom skin (no tools needed):** in **Settings → Skin**, select your skin, tap **Export**, and **tap the `"Finished exporting..."` notification right away** to Share/Save the `.osk` into **Downloads** before uninstalling (files left inside `exports/` are wiped on uninstall).

After this one-time reinstall onto the permanent signing key, future updates will install normally in-place (you will only ever need to reinstall again if an update fails or gets corrupted).

Scores aren't submitted while an **accessibility service** is turned on (auto-tappers use them). If one is active, TumThai shows its name on screen — turn that service off in Android's **Settings → Accessibility**, and score submission turns back on right away.

## On Linux {id=linux}

The **[Somtum Launcher](https://github.com/somtum-fun/somtum-launcher)** installs and updates TumThai, TumThai!Next, osu!(stable) (via osu-winello or Somtum's Wine), and 2008–2015 legacy clients for you — using the AppImage when FUSE is available, or unpacking the tarball automatically on systems without FUSE (such as NixOS). You can also set a launch prefix (like `gamemoderun`) in the launcher's Settings.

- **Any distro:** download from the [download page](/home/download) or run the one-line installer shown there.
- **Arch Linux (AUR):** install the prebuilt binary package (`somtum-launcher-bin`) or build from source (`somtum-launcher`):
  ```sh
  yay -S somtum-launcher-bin
  # or: paru -S somtum-launcher-bin
  ```
- **NixOS (Flake):** run directly or add `github:somtum-fun/somtum-launcher` to your `flake.nix` (wrapped in an FHS environment with Vulkan, PipeWire, FUSE, and Wine libraries included):
  ```sh
  nix run github:somtum-fun/somtum-launcher
  ```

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
