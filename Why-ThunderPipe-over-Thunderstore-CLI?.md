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
In theory, users could totally use TCLI for modding their game. However, in practice, regular users won't go out of there way to use it. Most people will use a mod manager like [Gale](https://galemodmanager.com/) or [r2modman](https://r2modman.com), which handle all that logic by themselves. The only use case of TCLI I have seen is within mod publishing workflows.

### Publishing Workflow
Although the commands for publishing are good, I dislike how it is integrated into the project. You need to create a TOML file that has a lot of unnecessary verbosity:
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

## How ThunderPipe improves on TCLI?
### Leaner tool
ThunderPipe is only meant for validating and publishing mods. It cannot install nor initialize a project configuration. This makes it less broad than TCLI, but more advanced on the features it has.

One important feature is validating mods. It allows to verify certain aspects of a mod (e.g.: `manifest.json`, dependency strings, etc) before even publishing it.

### Cleaner Workflow
Although the `ThunderPipe` project doesn't offer a workflow usable by developers, [its sister project](https://github.com/WarperSan/upload-thunderstore-package) does! Developers will only need to call this action in their workflow to publish their mod.

If a developer is unhappy with the provided workflow, they can simply make their own workflow with ThunderPipe's commands. `upload-thunderstore-package` is simply a stepping stone to use ThunderPipe, without requiring to learn it fully and make a workflow themselves.

## Issues with ThunderPipe
### Made by Third-Party
This project is not affiliated to the Thunderstore organization. Updates to Thunderstore could break ThunderPipe. There is also a risk to use a third-party solution. Although everything is open-sourced, malicious code could lay underneath.

> [!WARNING]
> The goal is not to make malicious code. It is simply a risk that needs to be pointed out.

### Cannot publish to multiple communities
While presenting the project to others, this issue was brought up. TCLI does allow you to publish a mod to multiple communities at once.

However, no concrete case where a mod *would* be published to multiple communities have been found. For most developers, this won't be an issue. They don't plan or can't publish the same mod in multiple communities.

A quick way to solve this issue would be to call the action multiple times with different communities. This isn't ideal, but this issue is rare.
