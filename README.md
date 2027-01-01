# LatestMediaHandler

## Original project

- Original repository: https://github.com/andrewjswan/mediaportal-latest-media-handler
- Original author(s): cul8er (original author), ajs (maintainer)
- Licence: GPL-3.0 (see LICENSE).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Latest Media Handler plugin for MediaPortal 1.39 (x86 + x64)

Ported to **MediaPortal 1.39** and built for **x86 and x64**. The plugin assembly is
AnyCPU, so the same DLL runs in both clients.

## Installation

Install `dist/LatestMediaHandler-2.5.0.2028.mpe1` from MediaPortal Configuration
via *Extensions -> File -> Install package*. The MPE1 package is produced by the
repo-local packaging script from `packaging/mpe1.json` after building the DLL:

```
python tools/build_mpe1.py --config packaging/mpe1.json --output dist/LatestMediaHandler-2.5.0.2028.mpe1
python tools/verify_mpe1.py dist/LatestMediaHandler-2.5.0.2028.mpe1
```

## Building

Requirements: Visual Studio Build Tools (MSBuild) and a MediaPortal 1.39
installation (`C:\Program Files\Team MediaPortal\MediaPortal` for the 64-bit
client, the x86 installation path for the 32-bit client).

```
msbuild LatestMediaHandler/LatestMediaHandler.csproj /t:Rebuild /p:Configuration=Release /p:Platform=AnyCPU ^
  /p:MediaPortalInstallPath="C:\Program Files\Team MediaPortal\MediaPortal\"
```

## Status

* builds against MediaPortal 1.39 (Release) with 0 errors
* loads in both the x86 and the x64 MediaPortal 1.39 test client
* package validated structurally and installed headless via MpeCore

## Skins

The package ships only the plugin payload and no `%Skin%` files. Maintained
MediaPortal 1.39 skins carry this plugin's layouts and media; the generic
`%Skin%\Generic\LatestMediaHandler.SkinSettings.xml` placeholder was removed in
2.5.0.2027, so skins without their own SkinSettings file no longer receive one
automatically.

Origin and licence: see `NOTICE.md`.
