# Bentley's Fast Food & Useful Stuff — Two-DLL Build

<p align="center">
  <img src="https://img.shields.io/badge/BentleyPlayz-Creator-8B5CF6?style=for-the-badge" alt="BentleyPlayz Creator" />
  <img src="https://img.shields.io/badge/Stardew%20Valley-1.6-2EA44F?style=for-the-badge" alt="Stardew Valley 1.6" />
  <img src="https://img.shields.io/badge/SMAPI-4.x-2563EB?style=for-the-badge" alt="SMAPI 4.x" />
  <img src="https://img.shields.io/github/actions/workflow/status/bentleyplayz59-creator/BentleysFastFood-OneMod-TwoDLLs/build.yml?branch=main&style=for-the-badge&label=build" alt="Build status" />
</p>

<p align="center">
  <a href="https://nightly.link/bentleyplayz59-creator/BentleysFastFood-OneMod-TwoDLLs/workflows/build/main/BentleysFastFood-FullMod-with-BusStopGuard.zip"><img src="https://img.shields.io/badge/DOWNLOAD-Latest%20Build-16A34A?style=for-the-badge&logo=githubactions" alt="Download latest full mod artifact" /></a>
  <a href="https://github.com/bentleyplayz59-creator/BentleysFastFood-OneMod-TwoDLLs/releases"><img src="https://img.shields.io/badge/RELEASES-GitHub-7C3AED?style=for-the-badge&logo=github" alt="GitHub Releases" /></a>
  <a href="https://discord.gg/g88sJZpdq9">Discord Support</a>
</p>

This build repository assembles **one SMAPI mod folder** containing the original Code and Content components, with two DLLs in Code:

- BentleyPlayz.FastFoodUsefulStuff.Smapi.dll — the entry DLL, patched to initialize the guard.
- BentleyPlayz.FastFoodUsefulStuff.BusStopGuard.dll — the BusStopGuard library.

The workflow builds the guard library and patcher, patches the original entry DLL, verifies the patch, assembles the mod folder, and checks that the package contains exactly two DLLs and the expected manifests.

## Download and install

1. Select **Download Latest Build** above.
2. Extract the downloaded artifact archive.
3. Copy the included BentleyPlayz FastFoodUsefulStuff folder directly into your SMAPI Mods directory.
4. Launch Stardew Valley through SMAPI.

The artifact contains the complete mod folder; keep its root folder intact. The guard settings file is created on first launch.

## Releases

Push a version tag matching v* to publish a ZIP with the mod folder at the archive root as a GitHub Release asset.

## Support

Join the [BentleyPlayz Discord Support Server](https://discord.gg/g88sJZpdq9) for help. Include your game version, SMAPI version, and SMAPI log when reporting an issue.
