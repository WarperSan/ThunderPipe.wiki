This page will go over the many ways this tool could be implemented into your project.

## Using `upload-thunderstore-package`
The most popular and simplest way is to use the `upload-thunderstore-package` action into your workflow. This action is the sister-project of this one. It implements the whole workflow of publishing: building, testing, validating then publishing.

You can take a look at it [here](https://github.com/WarperSan/upload-thunderstore-package). It is very easy to use, and can be combined with other actions to expand the possibilities. For example, a bash script can be added before it to fetch MSBuild properties to make the inputs.

## Using a Custom Workflow
If the provided workflow does not fill all your needs, it is possible to still use this tool in a custom workflow. All you need to do is install ThunderPipe via `dotnet tool install`. This will give you access to every command available.

## Manually using ThunderPipe
If workflows are not your thing, you can always install the tool locally and run the commands manually. This will allow you to have full control over the inputs and outputs.