So your DevOps project deployment completed successfully - but what actually happened?

Quite a lot actually:

* A DevOps project in you organisation in Azure DevOps
* A Git Repository in your project
* A build pipeline in your project
* A release pipeline in your project
* A Sample Web Application
* Infrastructure as Code (ARM Templates) to deploy the required Azure Services
* A Commit to place the Sample Application and IAC in the Git repository in Azure Repos
* A build and a release

The initial commit triggered the [[Build Pipeline to create a build | build-pipeline]]. When the build completed, it triggered the [[Release Pipeline to create a Release | release-pipeline]].  Take a look at those links shortly.

The build process idempotently creates and Azure Container Registry (ACR).  It then builds and tests the application, builds a docker image and pushes it to ACR.

The release process idempotently creates an Azure App Service, deploys the application by pulling the image from the ACR and deploying it to the App Service. It then runs Selenium UI Tests on the deployed application. The application is being monitored by Application Insights.

At this point, you have a DevOps project with CI/CD pipelines (including example unit and functional tests).  There is a summary page in Azure: 

![devops project in azure](https://github.com/nikkh/maug3010/blob/master/images/Devops-project-home-page.jpg)

There is a fully fledged project in Azure DevOps:

![devops project in devops](https://github.com/nikkh/maug3010/blob/master/images/azure-devops-project-in-devops.jpg)

And, of course, a running application:

![running application](https://github.com/nikkh/maug3010/blob/master/images/running-application.jpg)

The application endpoint is shown on the devops project summary page in azure - it will be of the format https://your-project-name.azurewebsites.net.

Next step is to [[change the sample application home page | Change-Application-Home-page]]
