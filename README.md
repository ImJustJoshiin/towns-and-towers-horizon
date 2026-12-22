# Towns and Towers (Horizon loader)

Loads the original, unmodified [Towns and Towers](https://modrinth.com/mod/towns-and-towers) 1.13.13 jar as world generation data in [Horizon](https://github.com/horizon-rust/horizon) for Minecraft 26.3.

This repository contains none of the mod's files. Horizon gets the original jar itself, or uses the one you already have.

The options that Cristel Lib adds in the original (turning structures off and changing how rare they are) and its Waystones add-on are not available here.

## Install

Download [towns_and_towers_horizon-1.13.13.hmod](https://github.com/ImJustJoshiin/towns-and-towers-horizon/raw/main/download/towns_and_towers_horizon-1.13.13.hmod) and put it in the instance's `horizon-mods` folder, not `horizon-native-mods`. In that folder the launcher can't read it, and it stops the Build button. Add the line `mod.towns_and_towers_horizon:true` to `horizon-mods.txt`, then restart the game. Horizon asks before it downloads the original jar.

Towns and Towers is by Kubek, Biban_Auriu and Cristelknight999, under CC-BY-NC-ND-4.0. They did not make or endorse this loader. The MIT license here covers only the loader's own files.
