# Enrico Sgiarovello

I'm a Game Design and Production student at Griffith Film School in Brisbane. Outside uni I build
software, mostly **Fablerift**, a MUD you can start playing in about a minute, along with its launcher,
installers, update system and hosting kit. I write all of it myself: 695 commits, currently at v1.8.3.

[![Play in your browser](https://img.shields.io/badge/Play%20now-fablerift-2ea44f?style=flat-square)](https://play.fablerift.net/)
[![Latest release](https://img.shields.io/github/v/release/SleepyE5/Fablerift-releases?style=flat-square&label=Fablerift)](https://github.com/SleepyE5/Fablerift-releases/releases/latest)
[![Licence](https://img.shields.io/badge/licence-all%20rights%20reserved-blue?style=flat-square)](https://fablerift.net/LICENSE)

## What I'm building

**Fablerift** is a text-based multiplayer RPG, server and client, in C# on .NET 9. Free to play and self-host. All rights reserved.

- Players join from a browser, Telnet or SSH, all on the same server. The browser client isn't a demo build.
- A native launcher and installers for Windows (MSI), Linux (AppImage) and macOS (arm64), with SHA-256
  checked downloads. The launcher updates itself and keeps the two previous installs for rollback.
- A web admin panel built into the server, and a public server list the client reads.
- Ten regions and 247 hand-written rooms: forest, coast, desert and frozen peak, changing with night and
  weather. Crafting, cooking, player trading, party dungeons and a five-chapter story.

The source is a private repo for now. The [release and download page](https://github.com/SleepyE5/Fablerift-releases)
is public, and it's what the launcher reads.

## Also here

- [**momentum-kit**](https://github.com/SleepyE5/momentum-kit): character movement for Unity 6, Unreal 5
  and Godot 4. Platformer, first person, third person and top-down motors. The platformers run the same
  simulation in all three engines, so a jump tuned in one feels the same in the others.
  [Try the 2D demo in the browser.](https://sleepye5.github.io/momentum-kit/)
- [**time-money**](https://github.com/SleepyE5/time-money): browser extension that shows prices as hours
  of work at your wage.
- [**linkcheck**](https://github.com/SleepyE5/linkcheck): finds broken links in Markdown files.
- [**tinysite**](https://github.com/SleepyE5/tinysite): static site generator in C#, small enough to read
  in one sitting.
- [**uptime**](https://github.com/SleepyE5/uptime): uptime monitor that lives in one repo and opens an
  issue when something goes down.
- [**pr-guard**](https://github.com/SleepyE5/pr-guard): GitHub Action that flags code changes with no test
  changes, oversized files and bad commit messages.
- [**slidelimit**](https://github.com/SleepyE5/slidelimit): sliding-window and token-bucket rate limiting
  for .NET.
- [**photo-randomizer**](https://github.com/SleepyE5/photo-randomizer) —
  C# tool that shuffles photos into a PowerPoint deck.

More on all of these at [sleepye5.github.io](https://sleepye5.github.io/).

## Open source contributions

One merged PR to [Mudlet](https://www.mudlet.org), [adding Fablerift to the "All games" catalog](https://github.com/Mudlet/Mudlet/pull/12629).

## Talk to me

For the game, the Fablerift Discord is the quickest way to reach me: [discord.gg/ecq88z7H9A](https://discord.gg/ecq88z7H9A).
Bug reports are fine on [the release repo](https://github.com/SleepyE5/Fablerift-releases) too.
