## Installation of new Gerrit
https://gerrit-review.googlesource.com/Documentation/install.html#requirements

## Add new user to Gerrit
`ssh-keygen -t rsa -C "alu_watcher@test.com"`

`cat id_doron.pub | ssh -p 29418 dshai@jenkins-slave-setup-mgrosz.test.com gerrit create-account --ssh-key – ALUwatcher`

/home/jenkins/.ssh/config:

> host gerrit<br>
>     user ALUwatcher<br>
>     hostname jenkins-slave-setup-mgrosz.test.com<br>
>     identityfile ~/.ssh/id_doron<br>
>     port 29418

`ssh gerrit`

## Others
[Gerrit with Jenkins: installation and configuration](http://dachary.org/?p=1716) <br>
[Migrate a remote Git repository to a new Gerrit project](http://stackoverflow.com/questions/26161390/migrate-a-remote-git-repository-to-a-new-gerrit-project)  <br>
[Migrating a Gerrit project into a different instance of Gerrit](http://stackoverflow.com/questions/17850483/migrating-a-gerrit-project-into-a-different-instance-of-gerrit) <br>
[gerrit with jenkins : installation and configuration](http://dachary.org/?p=1716) <br>
