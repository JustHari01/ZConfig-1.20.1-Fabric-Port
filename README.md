# ZConfig (UNOFFICIAL) — Fabric 1.20.1

An unofficial Fabric 1.20.1 backport of ZConfig, the small configuration library used to load TOML settings and let mod metadata override boolean settings or disable settings when a listed mod is present. It is intended for mod developers whose mods use the ZConfig API.

## Compatibility

- Minecraft Java Edition 1.20.1
- Fabric Loader 0.14.22 or newer
- Java 17 or newer

This library does not require Fabric API. It bundles Night Config TOML and Core 3.8.3 as nested libraries.

## What this port keeps

- Boolean and integer configuration entries with comments and default values.
- Integer constraints that clamp loaded values to the configured range.
- TOML settings stored in the Minecraft `config` directory.
- Mod metadata overrides through the `<modid>:overrides` custom value.
- Incompatibility declarations that force matching boolean entries off.

## Install

Install this JAR in the `mods` folder of the Fabric 1.20.1 instance. This is a developer library and is useful only when another mod targets its API.

## Credits and license

Original project: [ZConfig on Modrinth](https://modrinth.com/mod/zconfig)

Original source: [ZenXArch/FastNoise on Codeberg](https://codeberg.org/ZenXArch/FastNoise)

This port uses the upstream source snapshot at commit [`1772f644d82be9be32a2e302bfc48add9e4fa218`](https://codeberg.org/ZenXArch/FastNoise/commit/1772f644d82be9be32a2e302bfc48add9e4fa218).

The upstream repository declares the Mozilla Public License 2.0. This port preserves that license and the upstream attribution; see `LICENSE` and `NOTICE`. Port source and issue tracker: [JustHari01/ZConfig-1.20.1-Fabric-Port](https://github.com/JustHari01/ZConfig-1.20.1-Fabric-Port).

## AI disclosure

AI tools assisted with compatibility review, adapting build and mod metadata for Minecraft 1.20.1, creating the project icon, and preparing the port documentation and release materials. The original project and its author remain credited above.
