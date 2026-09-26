<!-- brandgen:header:start — generated from .github-private/brand/ecosystem.yaml, do not edit by hand -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-ru-dark.svg">
  <img alt="StrixPanel: Релизы, документация и issues панели" src=".github/assets/banner-ru-light.svg" width="100%">
</picture>

[English](README.md) · **Русский**

![stage: разработка](https://img.shields.io/badge/stage-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0-6B7280?style=flat-square&labelColor=0B0E1A)
<!-- brandgen:header:end -->

StrixPanel — панель управления хостингом для Ubuntu 24.04. Она управляет веб-серверами, сайтами, DNS, базами данных, почтой, бэкапами и безопасностью, на одном сервере или в кластере с ролями, распределёнными между нодами.

В этом репозитории находятся публичные релизы, документация и трекер задач.

## Чем управляет панель

| Область | Что входит |
|---|---|
| Веб-серверы | Nginx + PHP-FPM с WAF Coraza; режимы OpenLiteSpeed на PRO и выше; режим выбирается для каждого сайта |
| Кэширование | Memcached, Valkey, Varnish на всех тарифах |
| Сайты | Домены, SSL, установка CMS в один клик (WordPress, Bitrix, Joomla…) |
| DNS | PowerDNS: зоны и записи, шаблоны зон, master/slave-синхронизация |
| Данные | MySQL / MariaDB и PostgreSQL с веб-интерфейсом, FTP, файловый менеджер, cron, бэкапы |
| Почта | Postfix, Dovecot, Roundcube, Rspamd; DKIM, SPF, DMARC |
| Безопасность | nftables, CrowdSec, WAF, ClamAV, двухфакторный вход |
| Приложения | Python, Node.js и другие приложения в изолированных контейнерах `systemd-nspawn` |
| Кластеры | Мульти-серверный режим и переезд сайтов между нодами (PRO и выше) |

## Редакции

| | Free | Lite | PRO | Enterprise |
|---|:---:|:---:|:---:|:---:|
| Пользователей | 1 | 10 + 1 | без ограничений | без ограничений |
| Сайтов + почтовых доменов | 10 + 10 | 100 + 100 | без ограничений | без ограничений |
| Серверов | 1 + DNS | 1 + DNS | от 2 | оплата за ноду |
| Кластеров | — | — | 1 | несколько, гео-распределённые |
| Биллинг и тарифы | — | ✓ | ✓ | ✓ |

Lite, PRO и Enterprise также выходят в RU-редакциях. Enterprise RU добавляет ГОСТ TLS. Free — ознакомительный тариф, он не предназначен для хостинга сторонних клиентов.

## Установка

Первый публичный установщик будет опубликован в [Releases](https://github.com/strixpanel/StrixPanel/releases). К каждому артефакту релиза прилагаются `SHA256SUMS`, `BLAKE3SUMS` и подпись Ed25519.

## Обновления

Обновления атомарны: панель переключает версии через symlink, поэтому неудачное обновление откатывается мгновенно.

## Сообщить о проблеме

Откройте [issue](https://github.com/strixpanel/StrixPanel/issues). Укажите версию панели, версию ОС и что вы делали перед тем, как возникла проблема.
