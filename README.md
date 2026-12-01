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
bash <(curl -Ls https://raw.githubusercontent.com/rezafazli1375/sulduz_xui/main/install.sh) v2.9.4-sx.1
```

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

Default listening ports are unchanged (`2053` panel, `2096` subscription) — pick free ones at install time if another panel
already owns them. Inbound ports are always your responsibility: two panels on one host must not publish the same inbound port.

Upstream 2.9.4 forces a Let's Encrypt certificate (option 2, IP address) and stops the panel to grab port 80. On a host where
nginx already owns port 80 that both fails and disturbs the existing site, so this fork adds **option `0`: skip SSL** and keep the
panel on HTTP. Choose it, then front the panel with your existing HTTPS host if you need TLS.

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
