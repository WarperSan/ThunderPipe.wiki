This page will go over the many ways this tool could be implemented into your project.

> [!NOTE]
> The presented ways are not the only ones to use this tool.

## Using `upload-thunderstore-package`
The most popular and simplest way is to use the `upload-thunderstore-package` action into your workflow. [This Action](https://github.com/WarperSan/upload-thunderstore-package) is the sister-project of this one. It implements the whole workflow of publishing: building, testing, validating then publishing.

We suggest you take a look at it. It is very easy to use, and can be combined with other actions (for example, use MSBuild properties as the inputs).

## Using a Custom Workflow
As the provided workflow is simply a series of bash commands, you can simply create your own workflow to call the exact commands you want.

## Manually using ThunderPipe
If workflows are not your thing (they can be pretty hard), you can locally install the tool and run the commands manually. This will allow you to have full control over the inputs and outputs.