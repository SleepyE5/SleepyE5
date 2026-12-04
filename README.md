# Enrico Sgiarovello

Game Design and Production student at Griffith Film School, Brisbane. Outside of uni I build and ship
software myself — currently **Fablerift**, a modern MUD you can start playing in about a minute, plus the
launcher, installers, update system and hosting kit around it. Solo author, 695 commits and counting,
released through v1.8.3.

[![Play in your browser](https://img.shields.io/badge/Play%20now-fablerift-2ea44f?style=flat-square)](https://play.fablerift.net/)
[![Latest release](https://img.shields.io/github/v/release/SleepyE5/Fablerift-releases?style=flat-square&label=Fablerift)](https://github.com/SleepyE5/Fablerift-releases/releases/latest)
[![Licence](https://img.shields.io/badge/licence-all%20rights%20reserved-blue?style=flat-square)](https://fablerift.net/LICENSE)

<a href="https://play.fablerift.net/"><img src="https://sleepye5.github.io/assets/02-exploration.png" alt="Fablerift in the browser client, exploring Pinewood Vale" width="700"></a>

## What I'm building

**Fablerift** — text-based multiplayer RPG server and client in C# on .NET 9. Free to play, self-host and mod; all rights reserved.

- Players join from a browser, plain Telnet, or SSH against the *same* server — the browser client is the real
  world, not a demo build.
- Ships with native launcher and per-platform installers (Windows MSI, Linux AppImage, macOS arm64), SHA-256
  checked downloads, and a self-updating launcher that keeps the two previous installs for rollback.
- Embedded web admin panel for running a server, plus a public server list the client reads.
- Ten regions and 247 hand-written rooms — forest, coast, desert and frozen peak that change with night and
  weather; crafting, cooking, player trading, party dungeons and a five-chapter story.

The source is currently a private repo; the [release and download page](https://github.com/SleepyE5/Fablerift-releases)
is public and is what the launcher reads.

## Also here

- [**momentum-kit**](https://github.com/SleepyE5/momentum-kit) — character movement for Unity 6, Unreal 5
  and Godot 4. Platformer, first person, third person and top-down motors; the platformers run the same
  simulation in all three engines, so a jump tuned in one feels the same in the others.
  [Try the 2D demo in the browser.](https://sleepye5.github.io/momentum-kit/)
- [**time-money**](https://github.com/SleepyE5/time-money) — browser extension that shows prices in hours of
  work at your wage.
- [**linkcheck**](https://github.com/SleepyE5/linkcheck) — finds broken links in Markdown files before
  someone else does.
- [**tinysite**](https://github.com/SleepyE5/tinysite) — static site generator in C#, small enough to read
  end to end.
- [**uptime**](https://github.com/SleepyE5/uptime) — uptime monitor that lives in one repo and opens an issue
  when something goes down.
- [**pr-guard**](https://github.com/SleepyE5/pr-guard) — GitHub Action that flags code changes with no test
  changes, oversized files and lazy commit messages.
- [**slidelimit**](https://github.com/SleepyE5/slidelimit) — sliding-window and token-bucket rate limiting
  for .NET.
- [**photo_randomizor_and_powerpoint_maker**](https://github.com/SleepyE5/photo_randomizor_and_powerpoint_maker) —
  C# tool that randomises photos into a PowerPoint deck.

More detail on all of these at [sleepye5.github.io](https://sleepye5.github.io/).

## Open source contributions

One merged PR to upstream [Mudlet](https://www.mudlet.org): [listing Fablerift in the "All games" catalog](https://github.com/Mudlet/Mudlet/pull/12629).


## Talk to me

The Fablerift community Discord is the fastest way to reach me about the game — [discord.gg/ecq88z7H9A](https://discord.gg/ecq88z7H9A).
Issues and bugs on [the release repo](https://github.com/SleepyE5/Fablerift-releases) are equally welcome.
