[SonarCloud](https://sonarcloud.io/about) is an online code analysis service that helps you to manage [technical debt](https://en.wikipedia.org/wiki/Technical_debt).  One of DevOps primary objectives is to [shift-left](https://www.devopsonline.co.uk/devops-and-the-shift-left-trend/), and managing the quality of you code is one thing that will help you to achieve this.

It's a pretty simple matter to add SonarCloud analysis to you fledgling DevOps project.  The rest of this page shows you how.

> Note: SonarCloud online service can be started for free, but you cant use a Microsoft Account, you'll have to use an Azure Active Directory Account to register on SonarCloud.  Once SonarCloud is configured you will generate a token for access from Azure DevOps, which means you wont have problems running your DevOps with a Microsoft account and sonarcloud with a Work or School account (that's actually what I did here).

### Create a Free SonarCloud account

Navigate to <https://sonarcloud.io/about> and click 'Log In'.  Select Azure DevOps.  This is where you will need to log in with a work or school account. I'm using my microsoft.com email address you could use a work address, or a personal office 365 account. Grant access to your account if an OAuth permissions dialog appears.

When I registered I got a permissions error, but when I refreshed the screen I now have an empty sonarcloud account:

![empty sonarcloud account](https://github.com/nikkh/maug3010/blob/master/images/sonarcloud-empty-account.jpg
)

Click the + sign to the left of the account icon (in this case its the green square in the top right of the screen). From the menu that appears click 'create new organisation'. Enter a key (e.g. maugtest) and click continue.  On the next screen select the free plan:

![create sonarcloud organisation](https://github.com/nikkh/maug3010/blob/master/images/create-sonarcloud-organisation.jpg)

Click on the account icon .  Choose 'my account' -> security -> enter a token name (maug-devops?) and generate:

![generate sonarcloud token](https://github.com/nikkh/maug3010/blob/master/images/sonarcloud-token-generate.jpg)

> make a note of your token - you wont be able to see it again

### Add SonarCloud Analysis to your pipeline

**TO BE COMPLETED**

[[home | .]]