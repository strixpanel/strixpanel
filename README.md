<!-- brandgen:header:start — generated from .github-private/brand/ecosystem.yaml, do not edit by hand -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-en-dark.svg">
  <img alt="StrixPanel: Releases, documentation and issues for StrixPanel" src=".github/assets/banner-en-light.svg" width="100%">
</picture>

**English** · [Русский](README.ru.md)

![stage: build](https://img.shields.io/badge/stage-build-6B7280?style=flat-square&labelColor=0B0E1A)
<!-- brandgen:header:end -->

StrixPanel is a hosting control panel for Ubuntu 24.04. It manages web servers, sites, DNS, databases, mail, backups and security, on one server or across a cluster with roles split between nodes.

This repository holds public releases, documentation and the issue tracker.

## What it manages

| Area | Included |
|---|---|
| Web servers | Nginx + PHP-FPM with the Coraza WAF; OpenLiteSpeed modes on PRO and above; mode chosen per site |
| Caching | Memcached, Valkey, Varnish on every tier |
| Sites | Domains, SSL, one-click CMS installer (WordPress, Bitrix, Joomla…) |
| DNS | PowerDNS: zones and records, zone templates, master/slave sync |
| Data | MySQL / MariaDB and PostgreSQL with a web UI, FTP, file manager, cron, backups |
| Mail | Postfix, Dovecot, Roundcube, Rspamd; DKIM, SPF, DMARC |
| Security | nftables, CrowdSec, WAF, ClamAV, two-factor sign-in |
| Apps | Python, Node.js and other apps in isolated `systemd-nspawn` containers |
| Clusters | Multi-server mode with site moves between nodes (PRO and above) |

## Editions

| | Free | Lite | PRO | Enterprise |
|---|:---:|:---:|:---:|:---:|
| Users | 1 | 10 + 1 | unlimited | unlimited |
| Sites + mail domains | 10 + 10 | 100 + 100 | unlimited | unlimited |
| Servers | 1 + DNS | 1 + DNS | from 2 | per node |
| Clusters | — | — | 1 | several, geo-distributed |
| Billing and plans | — | ✓ | ✓ | ✓ |

Lite, PRO and Enterprise also ship as RU editions. Enterprise RU adds GOST TLS. Free is an evaluation tier and is not meant for hosting third-party clients.

## Installation

The first public installer will be published under [Releases](https://github.com/strixpanel/StrixPanel/releases). Each release artifact comes with `SHA256SUMS`, `BLAKE3SUMS` and an Ed25519 signature.

## Updates

Updates are atomic: the panel switches versions with a symlink, so a failed update rolls back instantly.

## Reporting a problem

Open an [issue](https://github.com/strixpanel/StrixPanel/issues). Include the panel version, the OS version and what you did right before the problem.
