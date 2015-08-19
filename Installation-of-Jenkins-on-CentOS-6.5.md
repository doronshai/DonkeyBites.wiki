# Installation
(taken from [https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Red+Hat+distributions](https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Red+Hat+distributions))
* sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo
* sudo rpm --import https://jenkins-ci.org/redhat/jenkins-ci.org.key
* sudo yum install jenkins<br>

# Configuration
* Open /etc/sysconfig/jenkinssudo for edit
* Change <b>JENKINS_HOME</b> to something like <b>/opt/jenkins</b>
* Change <b>JENKINS_USER</b> to <b>root</b>

# Take it up
* Execute `service jenkins start`

# Make git work with SSH to your git Server
* Generate dsa key `ssh-keygen -t dsa -C jenkins.2jira@alcatel-lucent.com`
* Set permissons on id_dsa `chmod 600 id_dsa`
* Add a config file that will look like this:<br>
`host stash`<br>
`user jenkins`<br>
`hostname stash`<br>
`identityfile ~/.ssh/id_dsa`<br>