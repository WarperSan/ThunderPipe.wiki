This page will explain why ThunderPipe might be more favorable to developers than TCLI.

> [!IMPORTANT]
> This page has been written as of [v0.2.5](https://github.com/thunderstore-io/thunderstore-cli/releases/tag/0.2.5) of TCLI, and [v0.2.0-beta](https://github.com/WarperSan/ThunderPipe/releases/tag/0.2.0-beta) of ThunderPipe. The information could change in the future.

## Overview
The idea behind Thunderstore CLI is to access Thunderstore's functionalities from the command-line. This includes:
- Installing a mod to a profile
- Uninstalling a mod from a profile
- Preparing a game for mods
- Running a game modded
- Initializing a new project configuration
- Building a package
- Publishing a package

## Issues with TCLI
### Realistic use
In theory, users could use TCLI for modding their game. It has the capabilities to do everything. In practice, users tend to not go out of their way to use it. Most people will use a mod manager like [Gale](https://github.com/Kesomannen/gale) or [r2modman](https://github.com/ebkr/r2modmanPlus), which handle all that logic by themselves. The most popular use case of TCLI is inside mod publishing workflows.

This creates a tool that is bloated, somewhat heavier for nothing.

### Publishing Workflow
Although the commands for publishing are good, how it is integrated into the project is less than desirable. To use it, you need to create a TOML file, containing unnecessary verbosity:
```toml
[config]
  schemaVersion="0.0.1"

[package]
  description="Adds an inventory to the ship, allowing it to store items and retrieve them."
  containsNsfwContent=false
  websiteUrl="https://github.com/LethalCompanyModding/ShipInventoryCommunity"

  #DependencyNamespace-ModName = "version.number.here"
  [package.dependencies]
    BepInEx-BepInExPack                ="5.4.2100"
    Evaisa-LethalLib                   ="1.1.1"
    WhiteSpike-Interactive_Terminal_API="1.3.0"

[build]
  icon  ="./icon.png"
  outdir="./build"
  readme="./../../README.md"

  [[build.copy]]
    source="./dist"
    target="./"

[general]
  repository="https://thunderstore.io"

[publish]
  communities=["lethal-company"]
  repository ="https://thunderstore.io"

  [publish.categories]
    lethal-company=["mods", "tweaks-and-quality-of-life", "performance", "furniture"]
```

This forces the repository to contain files and folders that are only used by TCLI.

## How does ThunderPipe improve upon TCLI?
### Leaner tool
ThunderPipe is only meant for validating and publishing mods. It cannot install nor initialize a project configuration. This makes it less broad than TCLI, but more advanced on the features it has.

One important feature is validating mods. This allows modders to verify certain aspects of their mod (e.g.: `manifest.json`, dependency strings, etc) before even publishing it.

### Cleaner Workflow
Although the `ThunderPipe` project doesn't offer a workflow usable by developers, [its sister-project](https://github.com/WarperSan/upload-thunderstore-package) does! Developers only need to call the action in their workflow to publish their mod.

Even if a developer is unhappy with the provided workflow, they can simply make their own workflow with ThunderPipe's commands. `upload-thunderstore-package` is simply a stepping stone to use ThunderPipe, without requiring to learn it fully and make a workflow manually.

> [!NOTE]
> If you want more information about how to implement ThunderPipe in your project, check out [this page](https://github.com/WarperSan/ThunderPipe/wiki/Implement-ThunderPipe-in-your-Project).

## Issues with ThunderPipe
### Made by Third-Party
This project is not affiliated to the Thunderstore organization. Updates to Thunderstore could break ThunderPipe.

### Cannot publish to multiple communities
TCLI allows you to publish a single mod to multiple communities at once. ThunderPipe has not taken this behavior, since no concrete case have been found where a mod *needs* to be published to multiple communities. For most developers, this won't be an issue, as they don't plan to or can't publish the same mod in multiple communities.

A simple way to solve this issue would be to simply call the right commands multiple times with different communities. This is not ideal, but as the problem is quite rare, it is the only viable solution available.