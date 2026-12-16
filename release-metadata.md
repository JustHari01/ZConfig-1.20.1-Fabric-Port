# ZConfig (UNOFFICIAL) — CurseForge release metadata

- Project title: `ZConfig (UNOFFICIAL)`
- Summary: `Unofficial Fabric 1.20.1 backport of ZConfig, a small TOML configuration library for mod developers.`
- Categories: Mods → API and Library
- Minecraft version: `1.20.1`
- Loader: `Fabric`
- Environment: `Client & Server`
- License: `MPL-2.0`
- Source: `https://github.com/JustHari01/ZConfig-1.20.1-Fabric-Port`
- Upstream: `https://modrinth.com/mod/zconfig`
- Source snapshot: `https://codeberg.org/ZenXArch/FastNoise/commit/1772f644d82be9be32a2e302bfc48add9e4fa218`
- Project icon: square PNG, 512×512, centered with safe margins
- Release file: `zconfig-fabric-1.20.1-unofficial-1.0.0-1.20.1.unofficial.1.jar`
- Release type: `Alpha`
- Changelog: `Initial Fabric 1.20.1 backport. Keeps TOML defaults, boolean and integer entries, metadata overrides, and incompatibility handling.`

## Description

An unofficial Fabric backport of ZConfig for Minecraft 1.20.1. ZConfig is a small configuration library for mod developers.

### Features

- TOML configuration files with comments and default values.
- Boolean and integer settings, including minimum and maximum constraints.
- Mod metadata overrides for boolean settings.
- Incompatibility declarations that disable a setting when a listed mod is loaded.

### Compatibility

- Minecraft 1.20.1
- Fabric Loader 0.14.22 or newer
- Java 17 or newer
- Fabric API is not required.

This is a developer library. It only provides behavior to mods built against the ZConfig API.

### Credits and license

ZConfig was created by ZenXArch. The original project and source are linked above. This backport preserves the upstream Mozilla Public License 2.0 and attribution. It is not affiliated with or endorsed by the upstream author.

### Test status

The Java 17 target build and remapped JAR completed successfully. A Minecraft client or server load has not yet been tested.

AI tools assisted with compatibility review, adapting build and mod metadata for Minecraft 1.20.1, creating the project icon, and preparing the release materials.
