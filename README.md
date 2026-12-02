# Sulduz XUI

**Sulduz XUI** is a rebranded, fully isolated fork of [3X-UI](https://github.com/MHSanaei/3x-ui) v2.9.4. Every identifier that could
collide with an existing 3X-UI / x-ui installation was renamed, so both panels can run on the same server at the same time,
each with its own binary, database, logs, systemd unit and control command.

## Coexistence notes

Installation, updates, uninstall, certificates and logs are fully separated. Two host-wide menu actions are **not** separable
and must only ever be run from one panel:

- BBR / `sysctl` tuning — it rewrites `/etc/sysctl.conf` in place, which is shared by every panel on the host.
- Fail2ban IP-limit jail — the jail itself is renamed to `sulduz_xui-ipl` so it no longer overwrites the upstream `3x-ipl` jail,
  but fail2ban config files and the ban state are still one per host.

## Install

```bash
bash <(curl -Ls https://raw.githubusercontent.com/rezafazli1375/sulduz_xui/main/install.sh)
```

No version argument is needed - the installer resolves the latest release. The install never asks a question and ends with:

| | |
|---|---|
| URL | `http://<server-ip>:1302/sulduzxui/` |
| Username | `admin` |
| Password | `admin` |
| TLS | none, plain HTTP |
| Subscription port | `2096` |

If `1302` is already taken the installer picks a free port and prints it. Override the request with
`sx_panel_port=1302 bash <(curl -Ls ...)`. **Change the password before exposing the panel** (`sulduz_xui` → option 6), and add
TLS later with option 19.

Control menu afterwards: `sulduz_xui`

## What makes it safe to run next to an existing x-ui panel

| Component | 3X-UI / x-ui | Sulduz XUI |
|---|---|---|
| Install folder | `/usr/local/x-ui` | `/usr/local/sulduz_xui` |
| Database folder | `/etc/x-ui/x-ui.db` | `/etc/sulduz_xui/sulduz_xui.db` |
| Logs | `/var/log/x-ui` | `/var/log/sulduz_xui` |
| systemd unit | `x-ui.service` | `sulduz_xui.service` |
| OpenRC script | `/etc/init.d/x-ui` | `/etc/init.d/sulduz_xui` |
| Control command | `x-ui` | `sulduz_xui` |
| Release asset | `x-ui-linux-amd64.tar.gz` | `sulduz_xui-linux-amd64.tar.gz` |
| TLS output folder | `/root/cert/<domain>` | `/root/cert-sulduz_xui/<domain>` |
| BBR sysctl file | `/etc/sysctl.d/99-bbr-x-ui.conf` | `/etc/sysctl.d/99-bbr-sulduz_xui.conf` |
| Xray API inbound | `127.0.0.1:62789` | `127.0.0.1:63789` |
| Xray metrics | `127.0.0.1:11111` | `127.0.0.1:11112` |
| Panel update source | `MHSanaei/3x-ui` releases | `rezafazli1375/sulduz_xui` releases |

`install.sh` and `update.sh` additionally abort when `XUI_MAIN_FOLDER` points at an `/x-ui` path, so the fork can never
overwrite an upstream installation. The in-panel updater and the CLI self-update were repointed to this repository: clicking
"update" inside Sulduz XUI can never pull an upstream 3.x release over your build.

Panel ports are fixed by this fork: **1302** for the web panel and **2096** for the subscription, so the defaults never collide
with the upstream 2053/8080 choices. Inbound ports are always your responsibility: two panels on one host must not publish the
same inbound port.

Upstream 2.9.4 forces a Let's Encrypt certificate during install and stops the panel to grab port 80. On a host where nginx
already owns port 80 that both fails and disturbs the existing site, so this fork installs on plain HTTP and leaves certificate
issuance to menu option 19 (or to your own reverse proxy).

## Loading a 3x-ui backup next to the running panel

`import_xui_db` takes a database copied from another 3x-ui / x-ui installation and makes it safe to run here:

```bash
sulduz_xui import-xui-backup /root/x-ui.db     # or menu option 27
```

It reads the source file only, keeps the current sulduz_xui database as `*.pre-import-<timestamp>`, and then re-applies the
isolated identity on the copy: web port, base path and subscription port stay as they are, certificate paths are cleared so the
panel does not start on the other host's TLS, the Telegram bot is left disabled so two panels cannot poll one token, the xray
API and metrics inbounds are moved to `63789` / `11112`, and any imported inbound whose port is already bound on this server is
disabled instead of stealing it from the running panel.

A backup taken from 3x-ui newer than 2.9.4 stores its clients in a separate table that this fork cannot read; the importer
detects that and stops before switching the panel over.

The Go module path (`github.com/mhsanaei/3x-ui/v2`) is intentionally kept, so upstream fixes stay mergeable.

> Built on 3X-UI by [MHSanaei](https://github.com/MHSanaei/3x-ui), licensed under GNU GPL v3. The original documentation
> below refers to the upstream project and its paths, not to this fork.

---

[English](/README.md) | [فارسی](/README.fa_IR.md) | [العربية](/README.ar_EG.md) | [中文](/README.zh_CN.md) | [Español](/README.es_ES.md) | [Русский](/README.ru_RU.md)


<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./media/3x-ui-dark.png">
    <img alt="3x-ui" src="./media/3x-ui-light.png">
  </picture>
</p>

[![Release](https://img.shields.io/github/v/release/mhsanaei/3x-ui.svg)](https://github.com/MHSanaei/3x-ui/releases)
[![Build](https://img.shields.io/github/actions/workflow/status/mhsanaei/3x-ui/release.yml.svg)](https://github.com/MHSanaei/3x-ui/actions)
[![GO Version](https://img.shields.io/github/go-mod/go-version/mhsanaei/3x-ui.svg)](#)
[![Downloads](https://img.shields.io/github/downloads/mhsanaei/3x-ui/total.svg)](https://github.com/MHSanaei/3x-ui/releases/latest)
[![License](https://img.shields.io/badge/license-GPL%20V3-blue.svg?longCache=true)](https://www.gnu.org/licenses/gpl-3.0.en.html)
[![Go Reference](https://pkg.go.dev/badge/github.com/mhsanaei/3x-ui/v2.svg)](https://pkg.go.dev/github.com/mhsanaei/3x-ui/v2)
[![Go Report Card](https://goreportcard.com/badge/github.com/mhsanaei/3x-ui/v2)](https://goreportcard.com/report/github.com/mhsanaei/3x-ui/v2)

**3X-UI** — advanced, open-source web-based control panel designed for managing Xray-core server. It offers a user-friendly interface for configuring and monitoring various VPN and proxy protocols.

> [!IMPORTANT]
> This project is only for personal usage, please do not use it for illegal purposes, and please do not use it in a production environment.

As an enhanced fork of the original X-UI project, 3X-UI provides improved stability, broader protocol support, and additional features.

## Quick Start

```bash
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
```

For full documentation, please visit the [project Wiki](https://github.com/MHSanaei/3x-ui/wiki).

## A Special Thanks to

- [alireza0](https://github.com/alireza0/)

## Acknowledgment

- [Iran v2ray rules](https://github.com/chocolate4u/Iran-v2ray-rules) (License: **GPL-3.0**): _Enhanced v2ray/xray and v2ray/xray-clients routing rules with built-in Iranian domains and a focus on security and adblocking._
- [Russia v2ray rules](https://github.com/runetfreedom/russia-v2ray-rules-dat) (License: **GPL-3.0**): _This repository contains automatically updated V2Ray routing rules based on data on blocked domains and addresses in Russia._

## Support project

**If this project is helpful to you, you may wish to give it a**:star2:

<a href="https://www.buymeacoffee.com/MHSanaei" target="_blank">
<img src="./media/default-yellow.png" alt="Buy Me A Coffee" style="height: 70px !important;width: 277px !important;" >
</a>

</br>
<a href="https://nowpayments.io/donation/hsanaei" target="_blank" rel="noreferrer noopener">
   <img src="./media/donation-button-black.svg" alt="Crypto donation button by NOWPayments">
</a>

## Stargazers over Time

[![Stargazers over time](https://starchart.cc/MHSanaei/3x-ui.svg?variant=adaptive)](https://starchart.cc/MHSanaei/3x-ui)
