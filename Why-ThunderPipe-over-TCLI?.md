<html><head></head><body><blockquote>
<p>[!IMPORTANT]
This page has been written as of <a href="https://github.com/thunderstore-io/thunderstore-cli/releases/tag/0.2.5">v0.2.5</a> of TCLI, and <a href="https://github.com/WarperSan/ThunderPipe/releases/tag/1.0.0">v1.0.0</a> of ThunderPipe. The information could change in the future.</p>
</blockquote>

## Overview

|Feature|TCLI|ThunderPipe|
|-|-|-|
|Install / Uninstall mods|:white_check_mark:|:x:|
|Run modded game|:white_check_mark:|:x:|
|Validate mod|:x:|:white_check_mark:|
|Publish mod|:white_check_mark:|:white_check_mark:|
|Publish to multiple communities|:white_check_mark:|:x:|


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
TCLI can publish a mod to multiple communities in a single command. ThunderPipe deliberately does not support this, in order to keep the tool focused. For developers targeting multiple communities, the straightforward workaround is to call the relevant command once per community. This keeps the workflow explicit and easier to audit.

## ThunderPipe's Approach
### Focused Scope

By limiting itself to validation and publishing, ThunderPipe avoids the overhead of features most developers never use. The tradeoff is intentional: less breadth, more depth on what matters for publishing workflows.

A notable addition over TCLI is mod validation, which lets developers catch issues with their `manifest.json`, dependency strings, and other package requirements before attempting to publish.

### Cleaner Workflow Integration

ThunderPipe does not ship with a ready-made workflow, but [upload-thunderstore-package](https://github.com/WarperSan/upload-thunderstore-package) provides one. Calling the action in your workflow is enough to publish a mod without needing to learn ThunderPipe's full command set.

Developers who want more control can build their own workflow directly with ThunderPipe's commands. `upload-thunderstore-package` is a ready-made entry point, useful to get started quickly, but not a requirement. For more detail on integrating ThunderPipe into your project, see [this page](https://github.com/WarperSan/ThunderPipe/wiki/Implement-ThunderPipe-in-your-Project).