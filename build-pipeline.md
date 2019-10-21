![build pipeline](https://github.com/nikkh/maug3010/blob/master/images/build-pipeline.jpg)

This build pipeline is pretty sophisticated for a 'getting started' sample.  The tasks are described below:

### Create Azure Container Registry
This step creates an Azure Container Registry resource in your Azure Subscription.  A container registry is a service that stores and distributes container images. Docker Hub is a public container registry that supports the open source community and serves as a general catalog of images. Azure Container Registry provides users with direct control of their images, with integrated authentication, geo-replication supporting global distribution and reliability for network-close deployments, virtual network and firewall configuration, tag locking, and many other enhanced features.  This build process will create a container image for the application, and store the image in ACR.

### Restore
This task is specific to .NET Core applications.  NuGet is a popular way to depend on code that you don't build. You can download NuGet packages by running the `dotnet restore` command either through the .NET Core task or directly in a script in your pipeline. You can download NuGet packages from Azure Artifacts, NuGet.org, or some other external or internal NuGet repository. The .NET Core task is especially useful to restore packages from authenticated NuGet feeds.

### Build
This task is specific to .NET Core applications. This task builds your application from source code (including the restored packages).

### Test
This task is specific to .NET Core applications. If you have test projects in your repository, then use the .NET Core task to run unit tests by using testing frameworks like MSTest, xUnit, and NUnit. For this functionality, the test project must reference Microsoft.NET.Test.SDK version 15.8.0 or higher. Test results are automatically published to the service. These results are then made available to you in the build summary and can be used for troubleshooting failed tests and test-timing analysis.

### Publish Functional Tests
This command ensures that the Functional (Selenium) Test project is copied to the build artifact.  This artifact is stored after the build completes.  The Functional Tests are run in the release pipeline, so having them in the artifact makes them easily accessible.

### Copy runsettings file
The runsettings file contains settings used when the Functional Tests are executed in the release pipeline.  (In this case its just the URL of the application that is used to run the selenium test against.  Again, its helpful if this is in the artifact.

### Publish WebApp
The publish webapp task literally publishes a web application.  In this case, its the sample application that was built in a previous step.  The Web application is published to the filesystem `$(System.DefaultWorkingDirectory)/PublishedWebApp` so that's available for the following docker command which builds the application into the docker image.

### Build an Image
This task builds a docker image using the instructions specified in a `dockerfile`.  In this case the dockerfile is part of the sample application and looks like this:

`FROM mcr.microsoft.com/dotnet/core/aspnet:2.2-stretch-slim`

`WORKDIR /app`

`COPY /aspnet-core-dotnet-core/ /app`

`ENTRYPOINT ["dotnet", "aspnet-core-dotnet-core.dll"]`

This simply pulls a standard .NET Core image, copies the application into a directory and sets the entrypoint that is invoked when the container is started.

### Push an Image
This docker task pushes the image built in the previous step to Azure Container Registry

### Copy ARM Templates
This utility task copies the ARM Templates (used in the release pipeline to create the Azure App Service that will host the application) into the Artifact so that they are available to the release process.

### Publish Artifact
This task publishes the putput artifact from the build pipeline.  Its configured so that the contents of `$(build.artifactstagingdirectory)` are zipped into the artifact, which is then stored with this particular build.
