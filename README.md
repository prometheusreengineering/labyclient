# minecraft-labyclient

A [Prometheus](https://github.com/prometheusreengineering/prometheus-minecraft) patch for LabyMod (Laby Client) that
unlocks every cosmetic and emote in your game, plus every emote wheel page and the LabyMod+ badge.

[![Download Count](https://img.shields.io/github/downloads/prometheusreengineering/minecraft-labyclient/total?style=for-the-badge)](https://github.com/prometheusreengineering/minecraft-labyclient/releases/)
[![Discord](https://img.shields.io/discord/1197794960985043034?style=for-the-badge&label=Discord&color=rgb(88%2C%20101%2C%20242)%20)](https://discord.gg/BFDWmPfmXg)
[![Unit tests](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fprometheusreengineering%2Fminecraft-labyclient%2Fbadges%2Funit-tests.json&style=for-the-badge)](https://github.com/prometheusreengineering/minecraft-labyclient/actions/workflows/verity.yml)
[![Verity](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fprometheusreengineering%2Fminecraft-labyclient%2Fbadges%2Fgames.json&style=for-the-badge)](https://github.com/prometheusreengineering/minecraft-labyclient/actions/workflows/verity.yml)
[![Coverage](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fprometheusreengineering%2Fminecraft-labyclient%2Fbadges%2Fcoverage.json&style=for-the-badge)](https://github.com/prometheusreengineering/minecraft-labyclient/actions/workflows/verity.yml)

## Compatibility

| Loader   | Versions                        |
|:---------|---------------------------------|
| Forge    | 1.8.9, 1.12.2, 1.20.1, 1.20.6+  |
| Fabric   | 1.16.5+                         |
| NeoForge | 26.1.2+                         |

That's every version LabyMod 4 runs with a mod loader, on the Minecraft versions it ships. Set the mod loader in the
LabyMod launcher's instance settings: the Prometheus loader is a mod, so an instance without one can't load it.

> [!IMPORTANT]
> This repo's releases aren't for you to download: they're for the
> [Prometheus loader](https://github.com/prometheusreengineering/prometheus-minecraft/releases/latest), which installs
> them for you.

## Features

- **Every cosmetic and emote unlocked**: everything in LabyMod's shop shows in your wardrobe and emote screens, ready to
  wear, customize and put on your emote wheel.
- **LabyMod+ in your game**: every page of the emote wheel, and the gold LabyMod+ badge by your name and in the tab
  list (a staff, partner or VIP rank you have stays the one shown). Only you see the badge. Features LabyMod's servers
  enforce (world sharing slots, party seats) stay as your account has them.
- **What you wear is saved**: the unlocked cosmetics you wear, their options and your emote wheel stay on this computer
  across restarts, since LabyMod's servers only save items you own. Items you own keep syncing as usual.
- **Nothing goes away**: a cosmetic LabyMod stops offering stays in your game.
- **Safe across LabyMod updates**: if an update changes something Prometheus hooks into, that part is skipped instead
  of crashing your game.
- **Checked on every LabyMod version**: every version and mod loader LabyMod ships is started in game every day.

> [!NOTE]
> Everything is unlocked in your game only. LabyMod's servers never hear about the unlocked items you wear or the
> emotes you play, so other players don't see them. LabyMod needs you signed in to LabyConnect (with a Microsoft
> account) to show your items at all.

## Files

Prometheus keeps its files in one folder, shared by every instance and launcher:

| OS      | Folder                                                 |
|:--------|--------------------------------------------------------|
| Windows | `%APPDATA%\.minecraft\prometheus`                      |
| macOS   | `~/Library/Application Support/prometheus`             |
| Linux   | `~/.local/share/prometheus`, or under `$XDG_DATA_HOME` |

To use another folder, set the `PROMETHEUS_FOLDER` environment variable. Inside it:

| File                       | What it holds                                                                  |
|:---------------------------|--------------------------------------------------------------------------------|
| `labyclient/wardrobe.json` | The unlocked cosmetics you wear, their options, and your emote wheel.          |
| `labyclient/cosmetics.json` | Every cosmetic LabyMod has ever listed, downloaded at each start, so ones it takes out stay yours. |
| `logs/labyclient.log`      | What Prometheus did, and anything it had to skip. Attach it to bug reports.    |

## Disclaimer

This project is intended for educational purposes only. We are not responsible for any damage caused by this project.

Prometheus is not affiliated with or endorsed by LabyMedia GmbH or LabyMod's developers. LabyMod and its cosmetics
belong to their owners. Using Prometheus may go against LabyMod's terms of service: you use it at your own risk,
including to your LabyMod account.

## License

AGPL-3.0-or-later © Prometheus Reengineering
