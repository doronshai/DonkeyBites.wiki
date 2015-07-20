#### Prerequisites (for both MERGE and PULL requests configurations) :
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
  * Payload URL: `http://<Jenkins_host>:<port>/Jenkins/github-webhook`. For example: `http://your_jenkins_server:9090/github-webhook/`
  * Choose application/x-www-form-urlencoded
  * Mark “Let me select individual events” and check for Push and Pull Request. (Pull request is not relevant but most likely you will use
both).
  * Press Add webhook button.
3. On Jenkins server – create new project
  * Source Code Management: Git
  * Add the repository properties. For example: