# History of somtum.fun

This page is about how somtum.fun came to be, and the updates that shaped it into what it is today. For the game itself, see the [osu! wiki](https://osu.ppy.sh/wiki).

## Pre-somtum {id=pre-somtum}

Before somtum, our developer [blueskychan_](/users/2), then known as fusemeow, tried running an osu! server backend on her Samsung Galaxy J6+ with her friends. The project went by the names **J6+ osu!bancho project** and **FuseMeow bancho project**, and it ran at `fusemeow.codes`.

![A J6+ osu!bancho project profile page, showing the player cookiezi online and playing VINXIS - Sidetracked Day [Infinity Inside], with 844 pp](img/j6-plus-cookiezi-profile.jpg "A player's profile on the J6+ osu!bancho project")

![The osu! leaderboard of the J6+ osu!bancho project, with five players, including mindeggcracked and blueskychan_](img/j6-plus-leaderboard.jpg "The J6+ osu!bancho project's leaderboard")

![A J6+ osu!bancho project profile page for the player Cookiezi, with 34,481 pp](img/j6-plus-cookiezi-34k-pp.jpg "The leaderboard's number one, Cookiezi, with 34,481 pp")

![A FuseMeow bancho project profile page for the player LiemHaveXperia, with 1,172 pp, best scores and recent scores](img/fusemeow-profile.jpg "A player's profile on the FuseMeow bancho project")

blueskychan_ later talked about private servers with miinr in miinr's Discord server, and somehow the conversation ended up with the name "somtum".

blueskychan_ also asked about a private server in the osu! Thailand Facebook group, and a few people said they would like to try it.

![A post in the osu! Thailand Facebook group asking "anyone interesting this server?", with a screenshot of the server's code and logs next to the game](img/facebook-group-post.jpg "blueskychan_'s post in the osu! Thailand Facebook group")

## 2024: Opening somtum.fun {id=2024}

`somtum.fun` first opened in 2024 on `bancho.py`, offering vanilla, Relax and Autopilot leaderboards under blueskychan_'s original three-lime logo. Word spread through the **osu! Thailand** community — several well-known players streamed on the server, bringing in waves of new registrations, plenty of Relax scores, and a few generous community donations that helped keep the server alive. Thank you to everyone who supported us back then!

![The 2024 somtum.fun homepage with the original three-lime logo, showing 7 online users and 90 registered users](img/somtum-2024-homepage.jpg "somtum.fun's homepage in 2024")

Even though our player base was still small, `somtum.fun` launched without any anti-cheat, and people tried to cheat on the leaderboards almost immediately. After a cheating incident in 2024, we started working on proper anti-cheat protections — beginning with server-side checks in v2.0 and eventually growing into our own client- and server-side anti-cheat stack during the TomYum era.

The idea of supporting **osu!lazer** also started in 2024. As early as March 2024, blueskychan_ was already experimenting with lazer ideas and talking with other private server owners about how a single server could handle both `osu!(stable)` Bancho and `osu!lazer` side by side.

![A Discord post from 31 March 2024 showing an osu!lazer Relax clip and joking "private server in lazer then. //jk"](img/lazer-idea-march-2024.png "31 March 2024: joking about an osu!lazer private server, two and a half years before TomYum")

## Late 2024–Mid 2025: Building v2.0, burnout, and temporary shutdown {id=2025-shutdown}

On **27 October 2024**, blueskychan_ started developing the next generation of the server — **somtum v2.0**. Because the original web frontend had too many problems, she began writing a brand-new custom frontend from scratch alongside a `bancho.py` fork, custom beatmap uploads, and @aeonvi's new lime logo on development builds.

With blueskychan_ working as the sole developer, burnout, personal life, and a failed QA check pushed the release back by roughly a year. By **mid-2025**, the server's DigitalOcean droplets were about to expire and the old 2024 stack had become too risky to leave running without time to maintain it properly — so `somtum.fun` was temporarily shut down for a year rather than leaving player data on an unmaintained setup.

## June 2026: Reopening with somtum v2.0 {id=somtum-v2}

On **[7 June 2026](/home/news/2026-06-07-somtum-v2-0-is-here)** — after two years without a major update and a full year offline — `somtum.fun` reopened with **somtum v2.0** (then stylized as *osu!somtum v2.0*), running our `bancho.py` fork behind the new custom frontend built from scratch:

- **Server-side anti-cheat with Circleguard:** background server-side replay checks powered by Circleguard alongside basic client-version verification (dedicated client-side anti-cheat came later in the TomYum era).
- **Guilds:** clan tags, leader/co-leader roles, guild profiles, total member playtime and guild rankings.
- **Experimental [osu!dan](/wiki/osu!dan):** 4K `osu!mania` Dan courses adapted from `danreform.com`.
- **Custom Beatmap Server & Custom Medals:** players could upload their own beatmaps in-game or on the web, and submit custom medal ideas for everyone to earn.

A follow-up update a week later (**[15 June 2026](/home/news/2026-06-14-new-update-june-15-2026)**) added `.osz2` in-game beatmap updating without deleting and re-uploading, beatmap discussion and hype pages, Relax anti-cheat tuning, and supporter checkout via TrueMoney, PromptPay and Stripe.

![A custom beatmap page on somtum v2.0 in June 2026, showing difficulty tabs, nominations and beatmap details](img/2026-06-v2-beatmap-page.png "somtum v2.0's custom beatmap page in June 2026")

![somtum v2.0's supporter checkout modal in June 2026 with TrueMoney, PromptPay and Stripe card options](img/2026-06-v2-store.png "Supporter checkout on somtum v2.0 (June 2026)")

## 12–13 October 2026: TomYum, osu-web, TumThai, and the 2008–2015 clients {id=tomyum-update}

Right after v2.0 reopened in June 2026, blueskychan_ tried building a **"dual Bancho"** by wiring `g0v0` and `bancho.py` into a single database. It didn't take long to hit a wall: their score formats, pp calculations and client jobs didn't line up, so bridging them cleanly would have been a nightmare.

![A Discord post from 18 June 2026 showing "Dual bancho first preview" with an osu!lazer client signed in](img/2026-10-dual-bancho-preview.jpg "18 June 2026: the short-lived 'dual Bancho' prototype before TomYum")

Instead, blueskychan_ started writing a brand-new server from scratch and got `osu!(stable)` working first — until burnout and school hit again. That was when **[Lilian](/users/410)** picked up the new codebase, built at full speed, and turned it into **[TomYum](/wiki/TomYum_(server))**: a single custom C# (.NET) Bancho core that speaks natively to both `osu!(stable)` and `osu!lazer`.

On **12 October 2026** (announced in **[A-a another somtum update](/home/news/2026-10-13-a-a-another-somtum-update)**), `somtum.fun` migrated off `bancho.py` onto **TomYum** (open-sourced as [TomYum-OSS](https://github.com/somtum-fun/TomYum-OSS)) and our fork of **[osu-web](https://github.com/ppy/osu-web)**, bringing every player's account, scores and custom medals along:

- **Shared leaderboards across lazer and stable:** **[TumThai](/wiki/Lazer_private_server)** launched for Windows, Linux, macOS and Android — able to see `osu!(stable)` scores on the exact same beatmap leaderboards, just like official osu!, alongside multiplayer, spectating, Ranked Play and the Daily Challenge.
- **75 rebuilt 2008–2015 osu! clients:** inspired by [Titanic!](https://osu.titanic.sh/)'s preservation work, we rebuilt 75 historical osu! releases (complete with pre-2014 TCP Bancho) so legacy builds play on the same server and leaderboards too.
- **The first Somtum Launcher, client-side anti-cheat & osu-web:** our dedicated client-side anti-cheat debuted in the TomYum era alongside a desktop launcher to install and update clients, paired with `osu-web` profiles, forums, wiki, beatmap discussions and BN/NAT/Medal Team panels.

![somtum.fun running on osu-web in October 2026 with @aeonvi's lime logo](img/2026-10-website.jpg "somtum.fun after moving to osu-web in October 2026")

![TumThai's startup disclaimer screen](img/2026-10-tumthai-start.jpg "TumThai, our osu!lazer client")

![The first release of Somtum Launcher in October 2026](img/2026-10-somtum-launcher.jpg "The first Somtum Launcher (October 2026)")

![A diagonal collage of osu! clients from 2008 to 2015 connected to somtum.fun](img/2026-10-old-clients.jpg "2008–2015 osu! clients rebuilt to connect to TomYum")

## 26 October 2026: Custom rulesets, TumThai!Next, and the PP calculator {id=custom-rulesets-update}

Two weeks later (**[Custom rulesets are here!](/home/news/2026-10-26-custom-rulesets-are-here)**), `somtum.fun` expanded what you could play in lazer:

- **Ranked [Custom rulesets](/wiki/Custom_rulesets):** one-click in-game installation from [rulesets.info](https://rulesets.info) (`sentakki`, `Tau`, `Rush!`, `Hishigata`, `soyokaze`, `osu!fps`, `FPSosu!`, `Swing`, `Sandbox`, `bosu` and `touhosu`), complete with global, country, Relax and Autopilot leaderboards, profile tabs and saved replays.
- **[TumThai!Next](/wiki/TumThai_and_TumThai!Next):** a second, experimental release stream running on our faster engine fork, introducing **Potato mode** for low-end PCs and phones plus a frame limiter going past 1,000 FPS.
- **Beatmap PP calculator & replay video rendering:** an interactive `somtum-pp` calculator built right into every beatmap page (converted maps, Relax and Autopilot included) and one-click replay video renders powered by [o!rdr](https://ordr.issou.best).

![TumThai's in-game Custom rulesets installer showing bosu, FPSosu!, Hishigata, osu!fps, Rush! and Sandbox](img/2026-10-26-custom-rulesets-install.jpg "Installing custom rulesets straight inside TumThai")

![Gameplay in the sentakki custom ruleset on Harumachi Clover](img/2026-10-26-custom-ruleset-gameplay.jpg "Playing sentakki on somtum.fun")

![TumThai!Next performance settings showing Potato mode and the high-FPS frame limiter](img/2026-10-26-tumthai-next-settings.jpg "TumThai!Next's engine and frame-limiter options")

![The built-in PP calculator on a somtum.fun beatmap page](img/2026-10-26-pp-calculator.jpg "The interactive PP calculator on every beatmap page")

## 6 December 2026–Now: Somtum Client, osu!droid, Pla-ra PP, and old.somtum.fun {id=december-2026-update}

After a month of late-night rewrites, **[6 December 2026](/home/news/2026-12-06-somtum-client-osu-droid-classic-website-and-december-update)** brought another major leap across every client and platform:

- **Goodbye Somtum Patcher, hello [Somtum Client](/wiki/Stable_client):** retired runtime DLL injection altogether in favour of a standalone `osu!(stable)` client (`Stable` and `Cutting Edge`, including the tournament client), managed by a brand-new **Somtum Launcher** for Windows and Linux (also available on Arch Linux AUR and NixOS).
- **Weighted PP for custom rulesets (`Pla-ra`), [osu!droid](/wiki/osu!droid), and mod rankings:** custom rulesets gained star ratings and weighted pp via **Pla-ra**, Android touchscreen play arrived with ranked **osu!droid (`DR`)**, and Rankings gained dedicated **Easy (`EZ`)**, **Flashlight (`FL`)**, **Touch Device (`TD`)** and **osu!droid (`DR`)** boards alongside Vanilla, Relax and Autopilot.
- **Classic website ([old.somtum.fun](https://old.somtum.fun)) & `[TEAM]` tags:** a classic osu! web frontend adapted from Titanic! for stable and legacy players, plus optional `[TEAM]` clan tags on in-game `osu!(stable)` leaderboards.
- **Next-generation anti-cheat (server & lazer client):** server-side replay detection upgraded to a model trained on **100,000+ replays**, while `osu!lazer` (**TumThai** / **TumThai!Next**) gained its own dedicated client-side anti-cheat alongside `Somtum Client`.
- **TumThai & TumThai!Next upgrades:** `.NET 11` runtime upgrade, a guided First-Run Setup with built-in benchmark, selectable **Spotlight / Torii-style / Rev 11** results screens, spectating `osu!(stable)` players from inside TumThai, and `somtum-pp` builds of **[tosu, gosumemory and danser](/wiki/Tools)**.

![The classic old.somtum.fun website showing news, online users graph, #osu chat and most played beatmaps](img/2026-12-old-web.jpg "old.somtum.fun — our classic web frontend")

![Playing osu!droid connected to somtum.fun on mobile](img/2026-12-osudroid.jpg "Ranked osu!droid gameplay on somtum.fun")

![The Rankings variant bar showing Vanilla, Relax, Autopilot, EZ, FL, TD and DR](img/2026-12-variant-rankings.png "Variant rankings across Vanilla, Relax, Autopilot, EZ, FL, TD and DR")

![TumThai's Rev 11 results screen showing accuracy, pp, hit distribution and leaderboard](img/2026-12-results-rev11.jpg "The selectable Rev 11 results screen in TumThai")
