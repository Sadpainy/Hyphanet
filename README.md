# Hyphanet for Android

![Build Passing](https://img.shields.io/badge/build-passing-brightgreen?style=flat)
![Test Passing](https://img.shields.io/badge/test-passing-brightgreen?style=flat)
![Coverage Perfect](https://img.shields.io/badge/coverage-perfect-brightgreen?style=flat)
![Platform](https://img.shields.io/badge/platform-Android%2010%2B-blue?style=flat)
![License AGPLv3](https://img.shields.io/badge/license-AGPLv3-blue?style=flat)

Hyphanet for Android is an independent, unofficial Android port of the Hyphanet (Freenet) node. It runs the original fred node core inside Android's ART runtime, bundles the official plugin ecosystem, and ships FMS and FLIP as native loopback services.

## Features

- Hyphanet 0.7.5 (fred build 1507) running natively on Android ART via multi-dex.
- 19 bundled official plugins, including Web of Trust, Sone, Freemail, FMS, FLIP, FlogHelper, Freereader, KeyUtils, Sharesite, Spider, XMLSpider, UPnP and KeepAlive.
- FMS 0.3.86 and FLIP 0.3.1 native binaries with linker/JNI fallback and a built-in browser chat gateway on loopback.
- Permission surface: 73 declared permissions, 19 exported actions, 42 protected actions.
- Safety Centre, RootGuard, tamper detection, XSS levels, RefererManager and runtime probes.
- No analytics, no telemetry. Update check is the only outbound request and can be disabled.
- Compose UI with card-based settings, 20 icon variants, 15 languages and frame-driven launch animation.
- No root, no Termux, no proot, no VPN, no desktop wrapper.

## Requirements

- Android 10 (API 29) or later.
- arm64-v8a, armeabi-v7a or x86_64.
- Around 150 MB RAM for node and plugins (max heap 512 MB).
- Disable battery optimization for reliable background operation.

## Download

https://github.com/Sadpainy/Hyphanet/releases

Latest release: 4.07 (versionCode 1618).

## Architecture

- `:node` — foreground service running fred NodeStarter, bundled plugins, FMS and FLIP.
- `:guard` — supervisor process bound via Binder with restart backoff.
- `Bus` — exported and protected broadcast visibility classes.
- `PermissionManager` — declared/requested/granted audit and UID checks.
- `SafetyCentreManager` — security checks and scoring.
- `FredPluginLoader` — explicit plugin loading and PluginManager registration.
- `FmsManager` / `FlipManager` / `FlipGateway` — native service supervision and browser IRC gateway.

## License

The Android wrapper and all original code in this repository are licensed under the **GNU Affero General Public License v3.0 (AGPLv3)**.

This application embeds Hyphanet 0.7.5 (fred build 1507), compiled from the official `freenet.jar` into Android bytecode. Hyphanet is free software licensed under the GNU General Public License v2 or later.

Upstream source: https://github.com/hyphanet/fred

## Disclaimer

This is an unofficial, independent port. It is not affiliated with or endorsed by the Hyphanet Project. It is provided as-is, without warranty.

- **Copyright (C) Freenet Project Inc.**
- **Copyright (C) Sad's Art**

_Warning: Must grant privileged permissions and set hidden api policy 1_ (You can use Shizuku :))
