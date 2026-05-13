# Migrating from TCLI

Migrating from TCLI to ThunderPipe is straightforward in practice, but a few things can make it feel daunting:

- Your existing CD workflow already works
- You may be unfamiliar with GitHub Actions workflows
- ThunderPipe requires learning a new tool and workflow

This page maps your existing TCLI configuration to ThunderPipe equivalents so you can migrate with minimal disruption.

## Minimal Migration

If your workflow relies on a `.toml` file, removing it entirely may feel like too large a change. A middle ground is a small adapter step that reads the `.toml` and forwards its values as environment variables, avoiding any restructuring.

The following example loads a TCLI `.toml` file using `yq`:

```yaml
- name: Load TOML
  shell: bash
  run: |
    FILE='path/to/file.toml'
    NAME=$(yq '.package.name' "$FILE")
    TEAM=$(yq '.publish.namespace' "$FILE")
    COMMUNITY=$(yq '.publish.communities[0]' "$FILE")
    CATEGORIES=$(yq ".publish.categories.$COMMUNITY[]" "$FILE")
    DESCRIPTION=$(yq '.package.description' "$FILE")
    DEPENDENCIES=$(yq '.package.dependencies | to_entries | .[] | .key + "-" + .value' "$FILE")
    WEBSITE=$(yq '.package.websiteUrl' "$FILE")
    HAS_NSFW=$(yq '.package.containsNsfwContent' "$FILE")

    echo "NAME=$NAME" >> $GITHUB_ENV
    echo "TEAM=$TEAM" >> $GITHUB_ENV
    echo "COMMUNITY=$COMMUNITY" >> $GITHUB_ENV
    echo "CATEGORIES=$CATEGORIES" >> $GITHUB_ENV
    echo "DESCRIPTION=$DESCRIPTION" >> $GITHUB_ENV
    echo "DEPENDENCIES=$DEPENDENCIES" >> $GITHUB_ENV
    echo "WEBSITE=$WEBSITE" >> $GITHUB_ENV
    echo "HAS_NSFW=$HAS_NSFW" >> $GITHUB_ENV

- uses: WarperSan/upload-thunderstore-package@v1
  with:
    name: ${{ env.NAME }}
    team: ${{ env.TEAM }}
    community: ${{ env.COMMUNITY }}
    categories: ${{ env.CATEGORIES }}
    description: ${{ env.DESCRIPTION }}
    dependencies: ${{ env.DEPENDENCIES }}
    website: ${{ env.WEBSITE }}
    has-nsfw: ${{ env.HAS_NSFW }}
    version: ${{ github.ref_name }}
    files: |
      ./src/bin/Release/MyMod.dll
    token: ${{ secrets.THUNDERSTORE_API_TOKEN }}
```

> [!NOTE]
> `communities[0]` only takes the first community. If you publish to multiple communities, call the action once per community.

## Complete Migration

For a cleaner break, removing the need for a dedicated publishing step in your workflow by integrating the [ThunderPipe.Sdk](https://www.nuget.org/packages/ThunderPipe.Sdk) directly into your `.csproj`. This removes the `.toml` file from your project, keeps a single source of truth for package metadata, and lets packing and publishing run as part of `dotnet build`.

First, add the SDK to your `.csproj`:

```xml
<Sdk Name="ThunderPipe.Sdk" Version="version.number.here" />
```

Then configure your Thunderstore properties. Most of them map directly to standard MSBuild properties you likely already have:

```xml
<PropertyGroup>
  <!-- These may already exist in your .csproj -->
  <Product>MyMod</Product>
  <Version>1.0.0</Version>
  <Description>Short description.</Description>
  <Authors>MyTeam</Authors>
  <RepositoryUrl>https://example.com/</RepositoryUrl>

  <!-- Thunderstore-specific -->
  <!-- Publish to multiple communities using ; as a separator -->
  <ThunderstoreCommunities>lethal-company;repo;peak</ThunderstoreCommunities>

  <!-- Global categories applied to all communities -->
  <ThunderstoreCategories>mods;libraries</ThunderstoreCategories>

  <!-- Per-community categories -->
  <ThunderstoreCommunityCategories>
    lethal-company=bepinex;
    repo=client-side/server-side/items;
    peak=faces
  </ThunderstoreCommunityCategories>

  <!-- Pack automatically after build -->
  <RunThunderPipePackAfterBuild>true</RunThunderPipePackAfterBuild>

  <!-- Publish automatically, e.g. only when triggered explicitly -->
  <RunThunderPipePublishAfterBuild Condition="'$(PublishTS)' == 'true'">true</RunThunderPipePublishAfterBuild>
</PropertyGroup>

<!-- Files to include in the package -->
<ItemGroup>
  <ThunderstoreFile Include="$(TargetPath)" Destination="plugins/" />
  <ThunderstorePackageFile Include="./README.md" />
  <ThunderstorePackageFile Include="./icon.png" />
</ItemGroup>

<!-- Thunderstore dependencies -->
<ItemGroup>
  <ThunderstoreDependency Include="BepInEx-BepInExPack" Version="5.4.2305" />
</ItemGroup>
```

To publish, pass your API token and trigger the build:

```bash
dotnet build -c Release -p:PublishTS=true -p:ThunderstoreToken=$THUNDERSTORE_API_TOKEN
```

Or in a GitHub Actions workflow:

```yaml
- name: Publish to Thunderstore
  run: dotnet build -c Release -p:PublishTS=true -p:ThunderstoreToken=${{ secrets.THUNDERSTORE_API_TOKEN }}
```

> [!NOTE]
> `Product`, `Version`, `Description`, `Authors`, and `RepositoryUrl` are standard MSBuild properties that the SDK reads automatically. If any of these conflict with your Thunderstore metadata, define the corresponding `Thunderstore*` property explicitly to override them.