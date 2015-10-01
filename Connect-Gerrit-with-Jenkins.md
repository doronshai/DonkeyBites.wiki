
##   Set the Gerrit admin user and work with rest APIs to manage Gerrit via jenkins OS

go to /etc/ssh/ssh_config and /etc/ssh/sshd_config and set
   
`PubkeyAuthentication yes `

on jenkins server, create config file / edit the config file on **~/.ssh** that will include this section

      host dev-gerrit.alucloud.local
          user dshai
          hostname dev-gerrit.local
          identityfile ~/.ssh/id_rsa_EXAMPLE
          port 29418

**Explanation**
* user is the gerrit login user that is part of the Administrators group
* hostname is the FQDN of the Hostname gerrit is installed on
* identityfile full path to your PRIVATE id_rsa file
* port is always 29418 as default for gerrit installations

Then run this command:

        cat id_rsa_EXAMPLE.pub | ssh -p 29418 dshai@dev-gerrit.local gerrit create-account --ssh-key - NAME_OF_USER

**Explanation**
* Which will create the NAME_OF_USER user 
* bind it with the id_rsa_EXAMPLE.pub key

##Creation and SSH Key setup for new gerrit voter user


##### Create new rsa key pair

        ssh-keygen -t rsa -C "sandbox_voter@devops.com"
        
##### Create new account with the new keypair in hand

        cat id_rsa_sandbox_voter.pub | ssh -p 29418 dshai@dev-gerrit.alucloud.local gerrit create-account --ssh-key - sandbox_voter