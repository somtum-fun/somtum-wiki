# osu!droid

**osu!droid** (`DR`) is osu! built for **touchscreens**, and it's a ranked mode on somtum.fun — brought to TumThai from an idea by **::lily::{ user=10 }**.

Instead of treating touch like a nerfed mouse play, osu!droid gives phone and tablet players proper touch gameplay, dedicated beatmap leaderboards, and rankings of their own.

## How to play {id=playing}

1. Install **TumThai!Next** or **TumThai** on your Android phone or tablet — or sideload the **TumThai** `.ipa` on your **iPhone or iPad (iOS & iPadOS)** — from the [download page](/home/download) (see [sideloading on iOS & iPadOS](/wiki/Lazer_private_server/Platforms#ios), or run it on any touchscreen device).
2. Switch to the **osu!** ruleset, open the **Mod select** screen, and pick **osu!droid (`DR`)** under *Conversion*.
3. Tap, stream and slide directly on the screen.

**On a PC without a touchscreen:** you can't play `DR` with a mouse or tablet pen, so the game stops you from starting a map with it — but you *can* turn `DR` on in song select to **filter beatmap leaderboards** and watch osu!droid replays.

<!-- TODO(owner-image): Screenshot of osu!droid (DR) selected on Android mod select / mobile gameplay -->

## What changes in gameplay {id=differences}

Selecting **osu!droid (`DR`)** adapts standard osu! beatmaps to match osu!droid's touch mechanics:

- **Larger circle size:** circle scale uses osu!droid's CS offset so notes remain comfortable to tap with fingers on a phone screen, with adjusted stack spacing.
- **osu!droid hit windows (`PR` option):** uses osu!droid's timing windows by default. Want stricter timing? Toggle **Precise timing (`PR`)** in the mod's settings.
- **Touch controls:** 3-cursor multi-touch input handling so fast streams and jumps register cleanly across fingers.
- **Sliders and spinners:** classic slider behaviour without requiring a fresh tap to start tracking, osu!droid's slider follow area, and osu!droid spin requirements on spinners.

## Scores, pp and rankings {id=scores}

- **Own leaderboards:** osu!droid has its own leaderboard on every ranked, approved, qualified and loved osu! beatmap, separate from PC and standard touch-device (`TD`) plays.
- **Own rankings and profile tab:** global and country rankings, plus an **osu!droid** tab on your profile with your rank graph, top plays and recent scores.
- **Performance points (pp):** ranked plays earn pp tuned for osu!droid's circle sizes and hit windows, weighted the same way as standard osu! (`95%` per spot).

## Mobile & replay notes {id=notes}

- **On iPhone and iPad (iOS & iPadOS):** osu!droid (`DR`) is supported in the unsigned **TumThai** `.ipa` on the [download page](/home/download) — install it with SideStore / AltStore, Sideloadly or TrollStore (see [On iPhone and iPad](/wiki/Lazer_private_server/Platforms#ios)).
- **Turn off accessibility services while playing on Android:** scores aren't submitted on Android while an accessibility service is active, because auto-tapper apps work through Android's Accessibility API. If one is turned on, TumThai shows its name so you can switch it off in **Settings → Accessibility**.
- **No video replay rendering:** pressing **Render replay** on a score page (or running `/render` on Discord) isn't available for `DR` scores because o!rdr doesn't support osu!droid replays. You can still download and watch every osu!droid replay inside TumThai.

## See also {id=see-also}

- [TumThai on every platform](/wiki/Lazer_private_server/Platforms)
- [TumThai and TumThai!Next](/wiki/TumThai_and_TumThai!Next)
- [Custom rulesets](/wiki/Custom_rulesets)
- [Performance points](/wiki/Performance_points)
