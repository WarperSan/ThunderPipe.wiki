Migrating from TCLI to ThunderPipe is straightforward in practice, but a few things can make it feel daunting:

- Your existing CD workflow already works
- You may be unfamiliar with GitHub Actions workflows
- TCLI has a familiar interface you're used to

This page walks through how to map your existing TCLI configuration to ThunderPipe so you can migrate with minimal disruption.

## Minimal Migration

Some may have the `.toml` workflow as a natural instinct. Removing it entirely would disrupt their workflow and slow them down. To combat this, it is possible to create an adapter to convert the `.toml` file into environment variables.

Here is an example that loads a TCLI `.toml` file using `yq`:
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
If you want to fully switch over to ThunderPipe, using an adapter is not the most efficient way to do it. In fact, the most efficient approach is to ditch the `.toml` file, and pull the values directly from the `.csproj`.

Here is an example using `dotnet msbuild`:
```yaml
- name: Load Project Properties
  shell: bash
  run: |
    get-dotnet-property() {
      local CSPROJ="path/to/file.csproj"
      
      for propertyName in "$@"
      do
        local VALUE=$(dotnet msbuild "$CSPROJ" --getProperty:"$propertyName")
        
        if [ -n "$VALUE" ]; then
            echo "$VALUE"
            return 0
        fi
      done
      
      echo ""
    }

    echo "NAME=$(get-dotnet-property 'Product')" >> $GITHUB_ENV
    echo "TEAM=$(get-dotnet-property 'Authors')" >> $GITHUB_ENV
    echo "DESCRIPTION=$(get-dotnet-property 'Description')" >> $GITHUB_ENV
    echo "WEBSITE=$(get-dotnet-property 'PackageProjectUrl' 'RepositoryUrl')" >> $GITHUB_ENV

- uses: WarperSan/upload-thunderstore-package@v1
  with:
    name: ${{ env.NAME }}
    team: ${{ env.TEAM }}
    community: 'community'
    categories: |
      category-a
      category-b
    description: ${{ env.DESCRIPTION }}
    dependencies: |
      dependency-a
      dependency-b
    website: ${{ env.WEBSITE }}
    version: ${{ github.ref_name }}
    files: |
      ./src/bin/Release/MyMod.dll
    token: ${{ secrets.THUNDERSTORE_API_TOKEN }}
```

> [!NOTE]
> With this example, `community`, `categories`, `dependencies` and `has-nsfw` are required to be hard-coded. To not hard-code them, you simply need to add custom properties for them and fetch them.
