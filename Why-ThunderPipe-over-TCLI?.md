> [!IMPORTANT]
> This page has been written as of <a href="https://github.com/thunderstore-io/thunderstore-cli/tree/ad356c3bb167ad92766f62dc5ea89b15e1272966">v0.2.5</a> of TCLI, and <a href="https://github.com/WarperSan/ThunderPipe/tree/ee3681d1de30c2799090e427ee8810f8fa5586b7">v1.0.3</a> of ThunderPipe. The information could change in the future.

## Overview

|Feature|TCLI|ThunderPipe|
|-|-|-|
|Install / Uninstall mods|:white_check_mark:|:x:|
|Run modded game|:white_check_mark:|:x:|
|Validate mod|:x:|:white_check_mark:|
|Publish mod|:white_check_mark:|:white_check_mark:|
|Publish to multiple communities|:white_check_mark:|:warning:|
|MSBuild integration|:x:|:white_check_mark:|

> - :white_check_mark: Fully Supported
> - :warning: Supported with limitations
> - :x: Not Supported

Thunderstore CLI (TCLI) provides command-line access to Thunderstore's full feature set. This includes: installing and uninstalling mods, preparing and running a modded game, initializing project configurations, and building and publishing packages.

ThunderPipe takes a narrower approach, focusing exclusively on validation and publishing.

This page explains the tradeoffs and why ThunderPipe may be a better fit for developers working on publishing workflows.

## Limitations of TCLI
### Practical Usage

In practice, TCLI's broader features see little use. Most players manage mods through dedicated managers like [Gale](https://github.com/Kesomannen/gale) or [r2modman](https://github.com/ebkr/r2modmanPlus), which handle installation and game setup on their own. As a result, TCLI's most common real-world use is inside mod publishing workflows, making its other features largely dead weight for most developers.

### Publishing Workflow

While TCLI's publishing commands work well, integrating it into a project requires a TOML configuration file that introduces metadata unrelated to the mod itself:

```toml
[config]
schemaVersion="0.0.1"

[package]
description="Adds an inventory to the ship, allowing it to store items and retrieve them."
containsNsfwContent=false
websiteUrl="https://github.com/LethalCompanyModding/ShipInventoryCommunity"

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

Fields like `schemaVersion` and both `repository` exist solely to satisfy TCLI, cluttering the repository with configuration that has no purpose beyond it.

## Limitations of ThunderPipe
### Third-Party Maintenance

ThunderPipe is not affiliated with the [Thunderstore organization](https://github.com/thunderstore-io). As with any third-party tool, there are two risks to be aware of:

- **Compatibility**: Changes to the Thunderstore API could break ThunderPipe without notice. It is recommended to pin a specific version in your workflow rather than always pulling the latest.
- **Trust**: ThunderPipe is not validated or signed by Thunderstore. You are responsible for auditing the code you run in your workflows.

### Single Community Per Publish
The ThunderPipe CLI deliberately publishes to one community at a time, in order to keep the tool focused. For developers targeting multiple communities, the straightforward workaround is to call the relevant command once per community. This keeps the workflow explicit and easier to audit.

Developers using the MSBuild SDK are not affected by this limitation, as it can handle multiple communities per publish.

## ThunderPipe's Approach
### Focused Scope

By limiting itself to validation and publishing, ThunderPipe avoids the overhead of features most developers never use. The tradeoff is intentional: less breadth, more depth on what matters for publishing workflows.

A notable addition over TCLI is mod validation, which lets developers catch issues with their `manifest.json`, dependency strings, and other package requirements before attempting to publish.

### Cleaner Workflow Integration

ThunderPipe offers two integration paths depending on your preference:

- **CLI / GitHub Actions**: via [upload-thunderstore-package](https://github.com/WarperSan/upload-thunderstore-package), publishing is a single action call in your workflow. Developers who want full control can also invoke ThunderPipe's commands directly.
- **MSBuild SDK**: [ThunderPipe.Sdk](https://github.com/WarperSan/ThunderPipe/tree/master/ThunderPipe.Sdk) integrates directly into your `.csproj`. Packing and publishing can run automatically after `dotnet build`, with no separate workflow required. Most package metadata (`Name`, `Version`, `Description`, `Authors`) is inferred from existing MSBuild properties, avoiding duplication.

For more detail on integrating ThunderPipe into your project, see [this page](https://github.com/WarperSan/ThunderPipe/wiki/Implement-ThunderPipe-in-your-Project).