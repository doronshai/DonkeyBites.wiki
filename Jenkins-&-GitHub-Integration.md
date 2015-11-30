Cool Guide - http://fourword.fourkitchens.com/article/trigger-jenkins-builds-pushing-github

#### Prerequisites (for both MERGE and PULL requests configurations):
* **IMPORTANT:** Jenkins server installed with port that it’s not “80”.
* Installed plugins:
  * Github OAuth Plugin
  * GitHub plugin
  * GitHub Pull Request Builder
  * Technical user in GitHub
  * SSH Keys created from Jenkins server:
      * ssh-keygen -t rsa -C "technical_user@somewhere.com"
      * Run “cat /root/.ssh/id_rsa.pub“ and copy the SSH key content
      * Test connection: ssh -T git@github.com
      * Add SSH key under: https://github.com/settings/ssh
      * Restart Jenkins


#### Jenkins configurations for MERGE REQUEST (direct push to master)
1. Add a webhook to your specific repository. `https://github.com/<ORG>/<REPO>/settings/hooks`
2. Add webhook:
  * Payload URL: `http://<Jenkins_host>:<port>/Jenkins/github-webhook`
  * Choose application/x-www-form-urlencoded
  * Mark “Let me select individual events” and check for Push and Pull Request. (Pull request is not relevant but most likely you will use
both).
  * Press Add webhook button.
3. On Jenkins server – create new project
  * Source Code Management: Git
  * Add the repository properties. For example:
![directPush](https://github.com/doronshai/DonkeyBites/blob/master/Wiki/GithubConfigurationCapture2.PNG)
  * Under build triggers check “Build when a change is pushed to GitHub”.



#### Jenkins configurations for PULL REQUEST

**Prerequisites:**

1. All of the above
2. Create an Application on the Organization level
   * Login with the new technical user to https://github.com/settings/developers and click on
Register new application.
   * For the Homepage URL, use the Jenkins URL (`http://<Jenkins_host>:<port>/Jenkins`)
   * For the Authorization callback URL, add `/securityRealm/finishLogin` to the jenkins URL
   * Click on ****Register Application**
3. Generate new Access Token for Jenkins
   * Login with the new bot user to `https://github.com/settings/tokens`
   * Click on Generate new token
   * Give it a name and tick the following options: `repo, write:repo_hook, gist, user`
   * Copy the token that you created – you will use it later in this manual.
   * Click on Save
4. Enable Jenkins Markup Formatter
   * Go to Jenkins Security configuration `<Jenkins_host>:<port>/Jenkins/configureSecurity/`
   * Change the Markup Formatter to Safe HTML
   * Click on Save
5. Manage Jenkins > configure system > GitHub Pull Request Builder section:
   * GitHub server api URL: `https://api.github.com`
   * Access Token: (add the token from above).

**Configurations steps:**

1. Add a webhook to your specific repository. `https://github.com/<ORGANIZATION>/<REPOSITORY>/settings/hooks`
2. Add webhook:
   * Payload URL: `http://<Jenkins_host>:<port>/Jenkins/github-webhook`
   * Choose `application/x-www-form-urlencoded`
   * Mark “Let me select individual events” and check for Push and Pull Request 
   * Press the Add webhook button.
3. On Jenkins server – create new project
   * Source Code Management: git
   * Add the repository properties.
   * Name: origin
   * Refspec: `+refs/heads/*:refs/remotes/origin/* +refs/pull/*:refs/remotes/origin/pr/*`
   * Branch Specifier: `${ghprbActualCommit}`
   * For example:
![pullRequest](https://github.com/doronshai/DonkeyBites/blob/master/Wiki/GithubConfigurationCapture.PNG)
   * Under build triggers check “GitHub Pull Request Builder” and check for “Use github hooks for build triggering”
   * Open “Advanced” and check for `Build every pull request automatically without asking (Dangerous!)`