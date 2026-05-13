This page covers the different ways to integrate ThunderPipe into your project.

## Using `upload-thunderstore-package`

The simplest way to get started is with the [`upload-thunderstore-package`](https://github.com/WarperSan/upload-thunderstore-package) GitHub Action, the companion project to ThunderPipe. It handles the full publishing pipeline (building, testing, validating, and publishing) in a single action call.

It is designed to be easy to drop into an existing workflow and can be combined with other actions as needed. For example, a step using `dotnet msbuild` can run before it to pull metadata directly from your `.csproj`.

## Using the MSBuild SDK

If you want publishing to run as part of your build rather than as a separate workflow step, the [ThunderPipe.Sdk](https://www.nuget.org/packages/ThunderPipe.Sdk) integrates directly into your `.csproj`. Packing and publishing can trigger automatically on `dotnet build`, with metadata inferred from standard MSBuild properties.

See [Migrating from TCLI](https://github.com/WarperSan/ThunderPipe/wiki/Migrating-from-TCLI) for a full configuration example.

## Installing ThunderPipe Directly

ThunderPipe can be installed as a standalone tool and invoked directly, whether in a custom workflow or locally for one-off publishes and configuration testing:

```bash
dotnet tool install ThunderPipe
```

This gives you access to every available command and full control over inputs and outputs.

## Using `ThunderPipe.Core`

For advanced use cases that go beyond the provided integrations, the [`ThunderPipe.Core`](https://github.com/WarperSan/ThunderPipe/tree/master/ThunderPipe.Core) library is available as a NuGet package. It exposes the same functionality that powers the CLI and the MSBuild SDK, and can be used to build your own tooling on top of it.

> [!TIP]
> Before building your own integration, consider [opening an issue](https://github.com/WarperSan/ThunderPipe/issues/new) to describe your use case. Your needs may already be on the roadmap, or they could shape a future feature that benefits everyone.