# Changelog

All notable changes to this app are documented here. The version number is the Dashy
version the app contains; see the
[Dashy releases](https://github.com/Lissy93/dashy/releases) for changes in Dashy itself.

## 4.10.10

- Dashy 4.10.10. See the [Dashy releases](https://github.com/Lissy93/dashy/releases) for what changed.

## 4.10.8

- Dashy 4.10.8. See the [Dashy releases](https://github.com/Lissy93/dashy/releases) for what changed.

## 4.10.4

- Dashy 4.10.4, which can give the groups of sub-items in a section their own colours,
  and completes the Chinese translations. See the
  [Dashy releases](https://github.com/Lissy93/dashy/releases) for what changed.

## 4.10.0

- Dashy 4.10.0. See the [Dashy releases](https://github.com/Lissy93/dashy/releases) for what changed.

## 4.9.18.1

- The app now has its own AppArmor profile, which limits what Dashy may read, write and run
  on Home Assistant OS. This raises the app's security rating from 6 to 7.

## 4.9.18

- Dashy 4.9.18. See the [Dashy releases](https://github.com/Lissy93/dashy/releases) for what changed.

## 4.9.17

- Dashy 4.9.17. Fixes themes and custom CSS on dashboards with several pages: a page's
  theme no longer carries over to the next, its custom CSS and stylesheets apply without a
  reload, and the default theme no longer flashes before them. A slow page no longer
  replaces the page you switched to. See the
  [Dashy releases](https://github.com/Lissy93/dashy/releases) for what changed.

## 4.9.12

- Dashy 4.9.12. Fixes auth headers being sent to lookalike origins, adds an `iconColor` option
  for items, and fixes workspace search. See the
  [Dashy releases](https://github.com/Lissy93/dashy/releases) for what changed.

## 4.9.0

- Dashy 4.9.0. See the [Dashy releases](https://github.com/Lissy93/dashy/releases) for what changed.

## 4.8.7

First release.

- Dashy 4.8.7, built from the official `lissy93/dashy` image.
- Login with your Home Assistant account in front of every page and file, optionally
  limited to a list of users, with a 15-minute lockout after repeated wrong passwords.
- The dashboard configuration (`conf.yml`) lives in the app configuration folder, with a
  starter dashboard on first start, and is included in Home Assistant backups.
- Configuration backups and hidden files are never served; Dashy itself only listens inside
  the app and runs as an unprivileged user.
- Optional REST API with its own token.
- Opens through **Open web UI**; English and Dutch option descriptions.
