I created a new account on gerrit, called alu_watcher with this command

ssh -p 29418 dshai@gerrit-server gerrit create-account alu_watcher 

then from another Linux server, I wanted to be able to connect to gerrit with this new bot user and therefore I created SSH key pair on this new server and using the following command, tried to add the public key to this user

`ssh -p 29418 dshai@gerrit-server gerrit set-account alu_watcher --add-ssh-key ssh-rsa AAAAB3NzaC1yc2EAAAABIwARAQEAxMzHJaHQrR/vtPArOPVfeAo4dHfxKiGBX7Kuz9bBcVid0Io8uHv5ZDz9VR4Ajk+DMva39Rfxn3Zfdz94WgC20vVlJ+XV+zs4v8FfkOFXEDJGw8Ma21coxMxHb2WAWbCauFUz9mAHlidDM0FWUJntd8HnnQ0te/s9dsqLyK1vqqfVWbVubYiWv35fSFlaJjaiK+CToq4WwdcT6/Fqg2w3M4M3QMH+7BOMV1/w+WFqkux/i+Uho5YtqSWROFE2vGNQzU4TM/+Hu+My0WXSxLVzwZZCW/ZxaJgJ1zD/jR28Q8PKvvLqEv607Qz+Oq6wJSKQTv3+yBBB/N4aR4vadN0elQ== alu_watcher@test.com `

and since I have some problems to connect with this new user - I want to somehow verify that this ssh key pair indeed was added to the user.

**The Question:** Is there any way to do this verification?

**Answer:** Run your ssh client with verbose flag to see if it's offering the key or not. Most likely you have created the private key with the wrong permissions (should be 400) or the .ssh directory (should be 700). 

**Issue solved :** In order to create an account with ssh key you need to create key pair (id_sample and id_sample.pub) and then execute something like this

cat id_sample.pub | ssh -p 29418 AdminUser@gerrit.server.fqdn gerrit create-account --ssh-key - gerrit_new_user

Where
AdminUser - already existing user which is admin on Gerrit
gerrit.server.fqdn - the fully qualified domain of the gerrit server
gerrit_new_user - the name for the new user that you want to create