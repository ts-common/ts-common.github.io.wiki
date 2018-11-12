# Adding new pipeline in Azure DevOps

## Code changes

1. Add [this Azure Pipelines configuration file](https://github.com/ts-common/ts-common.github.io/blob/master/examples/azure-pipelines.yml) to the root of the repository

1. Confirm all scripts defined in package.json are correct

1. Merge the changes to master branch

## Adding Azure Pipeline

1. Open https://dev.azure.com/azure-public/adx website

1. Go to Pipelines

1. Create new pipeline (New -> New build pipeline)

    1. Location: Choose "Github"

    1. Select a repository: Choose "Azure" from "Use an existing connection" and then repository you wish to add (If you can't find your repository, see if "Mine" option isn't checked)

    1. It should import the azure-pipelines.yml file added in the first steps

    1. Click on "Run"