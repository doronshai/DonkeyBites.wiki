To execute commands on Gerrit you need to SSH to it from another server using ssh key.

## Create a ssh key on the server that you will work from & Register it on Gerrit UI

1.	Execute:

       	ssh-keygen -t rsa -C <YOUR_EMAIL>@domain.com
	
	MAKE SURE that you do not overwrite on existing id_rsa file!

	Then press enter for all questions about password...

2.	Change directory to ~/.ssh

3.	Copy the generated key

	execute “cat id_rsa.pub” 
	
	copy the value

4.	Set the ssh key on Gerrit:

	login with your LDAP user to http://gerrit.host:8080

	On the right top corner of the screen, click on your name

	Click on settings

	Click on SSH Public Keys

   	Paste the key form above in the empty text box

	Click Add

## Create a config file for SSH

The config file (/root/.ssh/config) defines the settings about which id_rsa file to take per host.

1.	On the same server (from previous Step) create config file aside of the ssh key and configure it as follows:

        host dev-gerrit.domain.local
            user dshai
            hostname dev-gerrit.domain.local
            identityfile ~/.ssh/id_rsa_doron
            port 29418

## Execute commands on Gerrit

1.	Execute this command
 
        `ssh dev-gerrit.domain.local gerrit …`

	Thanks to the config file, This command will use the user dshai which is currently the single admin on the Gerrit server.