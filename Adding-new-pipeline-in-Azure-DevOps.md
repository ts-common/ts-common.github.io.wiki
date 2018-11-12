# Adding new pipeline in Azure DevOps

## Code changes

1. Add [this Azure Pipelines configuration file](https://github.com/ts-common/ts-common.github.io/blob/master/examples/azure-pipelines.yml) to the root of the repository

1. Confirm all scripts defined in package.json are correct

1. Merge the changes to master branch

## Adding Azure Pipeline

1. Open https://dev.azure.com/azure-public/adx website

1. Go to Pipelines/Build

1. Create new pipeline (New -> New build pipeline)

    1. Location: Choose "Github"

    1. Select a repository: Choose "Azure" from "Use an existing connection" and then repository you wish to add (If you can't find your repository, see if "Mine" option isn't checked)

    1. It should import the azure-pipelines.yml file added in the first steps

    1. Click on "Run"

1. Add the "public." prefix to the pipeline's name to avoid confusion with private pipelines

## Creating release

1. Open https://dev.azure.com/azure-public/adx website

1. Go to Pipelines/Releases

1. Edit "Publish to npmjs.com (@azure)" release

1. Add new artifact 

    1. Source type: Build

    1. Project: adx

    1. Source (build pipeline): The source that was created in the previous section

1. Click on the artifact and change the default version to "Latest from the build pipeline default branch with tags" and leave the "Tags" empty

1. Edit the newly created artifact's trigger (the thunder icon)

    1. Enable "Continuous deployment trigger"

    1. Add a build branch filter so it only releases builds from "master" branch

    1. Remember to click "Save"

## Updating the README file

1. Open https://dev.azure.com/azure-public/adx website

1. Go to Pipelines/Build

1. Click three dots in the right top corner and choose "Status badge"

1. Copy "Sample markdown" source code

1. Paste it at the top of the README file
