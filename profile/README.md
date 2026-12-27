# dartflight-labs

Small community lab in Germany. We build Linux tools around dart boards so a machine can sit next to the board and just work.

Maintained by [Ju](https://github.com/Dad-Ju). This is a hobby project. The org is new, and more Autodarts / dart-flight experiments may land here later.

**Community project — not affiliated with Autodarts GmbH.** Official Autodarts software and board: [autodarts.io](https://autodarts.io) · [play.autodarts.com](https://play.autodarts.com). This org does not replace the official product. The kiosk wraps a Linux desktop around it for people who want a dedicated board machine.

## How this is built

Say it straight: this work is written with substantial AI assistance — coding agents, repo rules, generated docs and scripts. Humans still own the product: what ships, what gets tested on a real board, and what lands on `main`. If something is wrong, that is on the maintainers.

We are open to people who want to contribute: code, quirks, docs, or testing. Issues and pull requests are welcome.

## Repositories

### [ad-kiosk](https://github.com/dartflight-labs/ad-kiosk)

Zero-touch Autodarts board kiosk for Debian, Ubuntu, and Raspberry Pi OS. Power on, Chrome opens the board, then [play.autodarts.com](https://play.autodarts.com). Lean on purpose, including older PCs that are a poor fit for a full desktop.

- [Releases](https://github.com/dartflight-labs/ad-kiosk/releases) — current installer ISOs and Pi images
- [Wiki](https://github.com/dartflight-labs/ad-kiosk/wiki)
- [README](https://github.com/dartflight-labs/ad-kiosk#readme)

![Kiosk desktop](https://raw.githubusercontent.com/dartflight-labs/ad-kiosk/main/share/screenshots/desktop.png)

![Board page](https://raw.githubusercontent.com/dartflight-labs/ad-kiosk/main/share/screenshots/board.png)

### [kiosk-quirks](https://github.com/dartflight-labs/kiosk-quirks)

Central catalog of optional extras: USB Wi-Fi helpers, the camera bandwidth helper, Darts-Hub, and similar. The default ISO stays quirk-free. Boards pick extras from this channel.

## Quickstart

On an existing Debian-family machine, from a checkout of [ad-kiosk](https://github.com/dartflight-labs/ad-kiosk):

```bash
sudo ./setup.sh
sudo reboot
```

Prefer a ready image? Grab the current installer from [ad-kiosk Releases](https://github.com/dartflight-labs/ad-kiosk/releases). Details: [Install](https://github.com/dartflight-labs/ad-kiosk/wiki/Install) · [ISO Builder](https://github.com/dartflight-labs/ad-kiosk/wiki/ISO-Builder).

## Docs

| Where | What |
| --- | --- |
| [ad-kiosk wiki](https://github.com/dartflight-labs/ad-kiosk/wiki) | Install, desktop, Settings, quirks, developing |
| [ad-kiosk README](https://github.com/dartflight-labs/ad-kiosk#readme) | Why, screenshots, version |
| [kiosk-quirks README](https://github.com/dartflight-labs/kiosk-quirks#readme) | Catalog layout and how to add a quirk |

## Contribute

Most people never open this org page; they land on a repo. If you are here and want to help:

1. Read [CONTRIBUTING.md](https://github.com/dartflight-labs/ad-kiosk/blob/main/CONTRIBUTING.md) and [Developing](https://github.com/dartflight-labs/ad-kiosk/wiki/Developing)
2. Open an issue with OS, quirks, and what you expected
3. Branch from `main`, keep the change small, run `./scripts/quality.sh`, open a PR

Quirk packages belong in [kiosk-quirks](https://github.com/dartflight-labs/kiosk-quirks). Core kiosk stays small. Start with [Quirks-Dev](https://github.com/dartflight-labs/ad-kiosk/wiki/Quirks-Dev) if you want to add hardware or community extras.

## Contact

- Bugs / ideas: [ad-kiosk issues](https://github.com/dartflight-labs/ad-kiosk/issues) or [kiosk-quirks issues](https://github.com/dartflight-labs/kiosk-quirks/issues)
- Maintainer: [Dad-Ju](https://github.com/Dad-Ju)
- Security: see [SECURITY.md](https://github.com/dartflight-labs/ad-kiosk/blob/main/SECURITY.md). Do not paste exploit detail into a public issue.

## Licenses

- [ad-kiosk](https://github.com/dartflight-labs/ad-kiosk): GPL-3.0-or-later
- [kiosk-quirks](https://github.com/dartflight-labs/kiosk-quirks): MIT for scaffolding and first-party packages unless a package says otherwise
- Downloaded programs (Autodarts, Darts-Hub, camera/Wi-Fi drivers, …) keep their own licenses
