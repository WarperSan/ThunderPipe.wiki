# ThunderPipe

ThunderPipe is a tool for validating and publishing mods to [Thunderstore](https://thunderstore.io/). It is designed to fit cleanly into a development workflow, whether through a GitHub Actions workflow or directly from `dotnet build` via the MSBuild SDK.

If you are already using [TCLI](https://github.com/thunderstore-io/thunderstore-cli), ThunderPipe is a focused alternative for the publishing side of your workflow. It drops the features most developers never use (mod installation, game setup, project initialization), in favor of going deeper on validation and publishing.

## Getting Started

- [Why ThunderPipe?](https://github.com/WarperSan/ThunderPipe/wiki/ThunderPipe-vs-TCLI): How ThunderPipe compares to TCLI and when to choose it.
- [Implement ThunderPipe](https://github.com/WarperSan/ThunderPipe/wiki/Implement-ThunderPipe-in-your-Project): How to integrate ThunderPipe into your project from scratch.
- [Migrate from TCLI](https://github.com/WarperSan/ThunderPipe/wiki/How-to-Migrate-from-TCLI-to-ThunderPipe): How to replace TCLI with ThunderPipe in an existing workflow.