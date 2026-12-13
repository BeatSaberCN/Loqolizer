# Loqolizer

[![GitHub Release](https://img.shields.io/github/v/release/BeatSaberCN/Loqolizer?label=stable-release)](https://github.com/BeatSaberCN/Loqolizer/releases/latest)
![GitHub Release Date](https://img.shields.io/github/release-date/BeatSaberCN/Loqolizer?style=social&label=release%20at)

[![GitHub Release](https://img.shields.io/github/v/release/BeatSaberCN/Loqolizer?include_prereleases&label=pre-release&)](https://github.com/BeatSaberCN/Loqolizer/releases)
[![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/BeatSaberCN/Loqolizer/auto-release.yml?label=auto-releasing)](https://github.com/BeatSaberCN/Loqolizer/actions/workflows/auto-release.yml)
![GitHub Release Date](https://img.shields.io/github/release-date-pre/BeatSaberCN/Loqolizer?style=social&label=release%20at)

Translate your game and mods with the power of community translations

This mod is for players. For modders, refer to [this](https://github.com/frto027/ssl10n.csv/tree/master).

## For this mod's developer...

Don't forget to clone submodules if you git clone this repo.

```
git clone --recursive https://github.com/BeatSaberCN/Loqolizer.git
```

or

```
git submodule init
git submodule update
```

Use `qpm s protobuf_build && qpm s build` to build.  
Use `qpm qmod zip` to get release mod.

## Embedded Data

This mod downloads translations from [ssl10n.csv](https://github.com/frto027/ssl10n.csv) at build time, including the translation's version number.

## Version check

During load time, the Loqolizer finds available mods and loads available translations for them. Every translate can declare a mod version range. Therefore, modders don't need to worry about translate compatibility issues between mod versions.

We use [Neargye/semver](https://github.com/Neargye/semver) to match the mod version range. Specifically, use version number `*` for any version. Otherwise, follow the README file in that library.

### Embedded Data Version Check

When the game starts, the mod checks every mod's id and version. The mismatched translation will be skipped. Malformed versions will be loaded.

### Online Data Version Check

WIP, online data download feature not available.

The mod will iterate over every available version of data for every mod, and use the first matched data.

# Protobuf Integration

- if you update `src/snapshot.proto`, you should install [protoc](https://github.com/protocolbuffers/protobuf/releases) and run `qpm s protobuf`.

# How to release this mod

For maintainers of this repo.

### Option 1: auto pre-release

This mode has been disabled for temporary.

In action `auto-release.yml`, the mod check if the latest release(including pre-release) is synchronized with `ssl10n.csv`. If not, auto bump version and make a pre-release. Based on the `master` branch.

The maintainer in this repo can test and update the pre-release to the latest release.

### Option 2: manual release

Simply push a version tag `v*.*.*`. This will trigger the action `build.yml,` which creates a draft release.

`git tag v0.6.4 && git push origin v0.6.4`

Make sure your release will not break `auto pre-release`. The next time when auto release happens, the version number is based on your release.

## Contribution Guide

Don't develop in the master branch unless your code is ready to use. This branch is used by auto update.

This does not apply to pull requests. Feel free to open pull requests to the master branch. the maintainer will handle it.

## Credits
* Frto027 (mod dev)
* [qe201020335](https://github.com/qe201020335)(original [PolyglotInject](https://github.com/qe201020335/PolyglotInject) mod development)
* [zoller27osu](https://github.com/zoller27osu), [Sc2ad](https://github.com/Sc2ad) and [jakibaki](https://github.com/jakibaki) - [beatsaber-hook](https://github.com/sc2ad/beatsaber-hook)
* [raftario](https://github.com/raftario)
* [Lauriethefish](https://github.com/Lauriethefish), [danrouse](https://github.com/danrouse) and [Bobby Shmurner](https://github.com/BobbyShmurner) for [template](https://github.com/Lauriethefish/quest-mod-template)
* Metalit for new [mod template](https://github.com/Metalit/quest-mod-template)
