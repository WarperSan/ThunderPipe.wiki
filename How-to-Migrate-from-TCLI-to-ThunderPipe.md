Migrating from TCLI to ThunderPipe can be quite the hassle. Although it is simple in practice, there are a lot of reasons why there is resistance:
- All the CD workflow works
- You could be unfamiliar with workflows
- There is a muscle memory to using TCLI

## How to Migrate?
Because of how ThunderPipe was made, migration from TCLI is simple. You simply need to load the values from the `.toml` file into environment variables. Here is an example using `yq`:
```bash
FILE='path/to/file.toml'

COMMUNITY=$(yq '.publish.communities[0]' "$FILE")
CATEGORIES=$(yq ".publish.categories.$COMMUNITY[]" "$FILE")
DESCRIPTION=$(yq '.package.description' "$FILE")
DEPENDENCIES=$(yq '.package.dependencies | to_entries | .[] | .key + "-" + .value' "$FILE")
WEBSITE=$(yq '.package.websiteUrl' "$FILE")
HAS_NSFW=$(yq '.package.containsNsfwContent' "$FILE")
``` 

This isn't perfect, but it keeps the input file while using ThunderPipe