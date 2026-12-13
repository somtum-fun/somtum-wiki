# History of somtum.fun

This page is about how somtum.fun came to be. For the game itself, see the [osu! wiki](https://osu.ppy.sh/wiki).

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

`somtum.fun` opened in 2024 on `bancho.py`, offering vanilla, Relax and Autopilot leaderboards under blueskychan_'s original three-lime logo. Word spread through the **osu! Thailand** community — several popular players streamed on the server, bringing in waves of new registrations, plenty of Relax scores, and a few generous community donations that helped keep the server running. Thank you to everyone who supported us back then!

![The 2024 somtum.fun homepage with the original three-lime logo, showing 7 online users and 90 registered users](img/somtum-2024-homepage.jpg "somtum.fun's homepage in 2024")

Even though our player base was still small, `somtum.fun` launched without a client anti-cheat, and people tried to cheat on the leaderboards almost immediately. After a cheating incident in 2024, our lead developers began building our own dedicated anti-cheat — designed to go much further than what typical private servers ran — so legitimate plays on `somtum.fun` would stay protected.

The idea of supporting **osu!lazer** also started in 2024. As early as March 2024, blueskychan_ was experimenting with lazer ideas and talking with other private server owners about how one server could handle both `osu!(stable)` Bancho and `osu!lazer` side by side.

![A Discord post from 31 March 2024 showing an osu!lazer Relax clip and joking "private server in lazer then. //jk"](img/lazer-idea-march-2024.png "March 2024: joking about an osu!lazer private server, two and a half years before TomYum")

## Late 2024–2025: "somtum v2.0" and temporary shutdown {id=2025-hiatus}

By late 2024 and into 2025, work began on the next generation of the server, originally called **somtum v2.0**. At that stage it still ran on a `bancho.py` fork, paired with a new web frontend, custom beatmap uploads, and @aeonvi's new lime logo on development builds.

Developer burnout on blueskychan_'s side slowed the project down and delayed the update by roughly a year. In mid-2025, with our DigitalOcean droplets set to expire and not enough time to maintain the ageing stack safely against security risks, `somtum.fun` was temporarily shut down rather than leaving an unmaintained setup online.

## October 2026–Now: Reborn with TomYum, osu-web, and TumThai {id=tomyum-era}

When development picked back up, what remained of the `somtum v2.0` plan turned into a ground-up rebuild by [blueskychan_](/users/2) and [Lilian](/users/410) — dropping `bancho.py` altogether for **[TomYum](/wiki/TomYum_(server))**, our custom-built C# (.NET) server core, paired with our fork of **[osu-web](https://github.com/ppy/osu-web)** (and **[old.somtum.fun](https://old.somtum.fun)** for players who prefer the classic layout).

On **12 October 2026**, `somtum.fun` moved onto TomYum, carrying over every player's account, scores and custom medals from the earlier era. That 2024 goal of uniting `osu!(stable)` and `osu!lazer` finally shipped:

- **[TumThai](/wiki/Lazer_private_server)** and **[TumThai!Next](/wiki/TumThai_and_TumThai!Next)** — our `osu!lazer` clients for Windows, Linux, macOS and Android, sharing the exact same account and beatmap leaderboards as stable.
- **[Somtum Client](/wiki/Stable_client)** and **[Somtum Launcher](/home/download)** — retiring the old injector patcher in favour of a clean standalone `osu!(stable)` build (`Stable` and `Cutting Edge`), alongside **75 rebuilt 2008–2015 legacy clients** and **[osu!droid](/wiki/osu!droid)**.
- **More ways to play** — server-side `somtum-pp` across vanilla, [Relax and Autopilot](/wiki/Relax_and_Autopilot), ranked [Custom rulesets](/wiki/Custom_rulesets) powered by `Pla-ra` (Touhosu, Sentakki, Tau, Rush! and more), [osu!dan](/wiki/osu!dan) courses, community beatmap ranking on [BN Management](https://bn.somtum.fun), and custom builds of [tosu, gosumemory and danser](/wiki/Tools).
