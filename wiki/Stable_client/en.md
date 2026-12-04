# The Somtum stable client

The **Somtum stable client** is osu!(stable) built for somtum.fun, with our anti-cheat inside. There is no patcher to start: open it and play. Your scores share one leaderboard with lazer (TumThai), osu!(stable) through the patcher, and the old 2008-2015 clients.

It runs on Windows (and on Linux through Wine) and needs **.NET Framework 4.7.2**, which Windows 10 and 11 already have.

## Install it {id=install}

There are two ways. Both give you the same game.

- **The Somtum Launcher** (easiest): download it from the [download page](/home/download), open the stable client section, pick a stream and press **Install**. The launcher keeps it up to date.
- **The installer**: download `somtum-stable-setup-stable40.exe` (Stable) or `somtum-stable-setup-cuttingedge.exe` (Cutting Edge) from the [download page](/home/download). It is one small file (about 4 MB) that downloads the rest. Run it and answer one question:
  - **Yes, use my osu!**: it uses your existing osu! folder, so your songs, skins and settings come along. Your osu! folder is only read, never changed.
  - **No, start fresh**: you don't have osu! installed. The installer downloads osu!'s sound and graphics files from ppy's own servers (about 12 MB).

By default it installs to `%LOCALAPPDATA%\somtum\<stream>`, and you can pick another folder under **Install location**. After that the installer file can be deleted; use the desktop shortcut.

## Stable or Cutting Edge? {id=streams}

The stable client comes in two streams, like osu! itself:

- **Stable**: the same as osu!'s stable release. Pick this if you are not sure.
- **Cutting Edge**: osu!'s newer, test version.

The two streams install to separate folders, so you can have both. To switch, pick the other stream in the Somtum Launcher (or run the other stream's installer) and start that one. You can't change the stream from inside the game: our client takes its updates from somtum.fun, not from osu!'s own updater.

## Make your account {id=account}

Make your account in the game, not on the website: start the client, register there, then sign in to this website with the same name and password.

## Uninstall {id=uninstall}

- **Windows Settings > Apps**: find "Somtum stable client (Stable)" or "(Cutting Edge)" and press Uninstall.
- Or press **Uninstall** next to the stable client in the Somtum Launcher.

Your songs, skins, replays and scores are kept unless you tick the box to delete them. If the client used your own osu! folder, that folder is never touched.

## Common problems {id=problems}

- **"The stable client's anti-cheat (pkms.dll) is missing"**: reinstall the client from the launcher, or run the installer again. If your antivirus removed it, restore it in Windows Security > Virus & threat protection > Protection history.
- **"needs .NET Framework 4.7.2"**: install it from Microsoft (the message has a link), then start the client again.
- More: [Common problems](/wiki/Help_centre/Common_problems) and the [FAQ](/wiki/FAQ).

## More {id=more}

- [Connecting osu!(stable) to a private server](/wiki/Stable_private_server)
- [Old clients](/wiki/Old_clients)
- [Relax and Autopilot](/wiki/Relax_and_Autopilot)

somtum.fun is fan-run and not affiliated with ppy Pty Ltd.
