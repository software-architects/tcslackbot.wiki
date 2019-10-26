Azure Pipelines allow us to automatically build and deploy our project. For more information visit [Get started with Azure Pipelines](https://docs.microsoft.com/en-us/azure/devops/pipelines/get-started/?view=azure-devops).

## Workflow

- Set dotnet version to 3.0.x
- Restore dependiencies
- Build projects
- Run tests
- Publish test results
- Publish artifacts

You can find our configuration [here](https://github.com/software-architects/tcslackbot/blob/master/azure-pipelines.yml).

## Resources

- [Build, test, and deploy .NET Core apps](https://docs.microsoft.com/en-us/azure/devops/pipelines/ecosystems/dotnet-core?view=azure-devops)