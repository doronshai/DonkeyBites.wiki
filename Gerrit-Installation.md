Main flow is described here - https://gerrit-review.googlesource.com/Documentation/install.html

example of configuration - http://mageconfig.blogspot.co.uk/2014/06/configure-gitgerrit-with-open-ldap-for.html

##### mysql Installation
* login with with root
* Install mysql-server if missing
* Using this guide - https://devops.profitbricks.com/tutorials/install-mysql-on-centos-7/
* Execute this commands (change password to whatever you want...)

     `      mysql`

      `CREATE USER 'gerrit2'@'localhost' IDENTIFIED BY 'password';`

      `CREATE DATABASE reviewdb;`

      `GRANT ALL ON reviewdb.* TO 'gerrit2'@'localhost';`

      `FLUSH PRIVILEGES;`

      `Test that you can login with the following command`

      ``mysql -u gerrit2 -p``

and then type the password that you defined before

Create User and gerrit folder
login with root
mkdir -p /opt/gerrit2
adduser gerrit2
su gerrit2
cd /home/gerrit2
su -
chown gerrit2 /opt/gerrit2/

Gerrit Site Initialization
login with gerrit2
execute:   java -jar gerrit.war init -d /opt/gerrit2
For current gerrit instance the parameters that we used are:
Using secure store: com.google.gerrit.server.securestore.DefaultSecureStore
*** Git Repositories
***
Location of Git repositories [git]:
*** SQL Database
***
Database server type [mysql]:
Server hostname [localhost]:
Server port [default]:
Database name [reviewdb]:
Database username [gerrit2]:
Change gerrit2's password [y/N]? y
gerrit2's password :
confirm password :
*** Index
***
Type [LUCENE/?]:
*** User Authentication
***
Authentication method [LDAP/?]:
LDAP server [ldap://135.248.16.241]:
LDAP username [CN=Doron Shai,OU=CloudEnaUsers,DC=alucloud,DC=local]:
Account BaseDN [dc=alucloud,dc=local]:
Group BaseDN [ou=Groups,dc=alucloud,dc=local]:
*** Review Labels
***
Install Verified label [y/N]? y
*** Email Delivery
***
SMTP server hostname [smtp.alucloud.local]:
SMTP server port [(default)]:
SMTP encryption [NONE/?]:
SMTP username [?]:
Change ?'s password [y/N]?
*** Container Process
***
Run as [gerrit2]:
Java runtime [/usr/lib/jvm/java-1.7.0-openjdk-1.7.0.85.x86_64/jre]:
Upgrade /opt/gerrit2/bin/gerrit.war [Y/n]?
Copying gerrit.war to /opt/gerrit2/bin/gerrit.war
*** SSH Daemon
***
Listen on address [*]:
Listen on port [29418]:
*** HTTP Daemon
***
Behind reverse proxy [y/N]?
Use SSL (https://) [y/N]?
Listen on address [*]:
Listen on port [8080]:
Canonical URL [http://dev-gerrit.alucloud.local:8080/]:
*** Plugins
***
Installing plugins.
Install plugin reviewnotes version v2.11.2 [y/N]?
Install plugin replication version v2.11.2 [y/N]?
Install plugin download-commands version v2.11.2 [y/N]?
Install plugin singleusergroup version v2.11.2 [y/N]?
Install plugin commit-message-length-validator version v2.11.2 [y/N]?
Initializing plugins.
No plugins found with init steps.
Initialized /opt/gerrit2
After initialization is done change directory to /opt/gerrit2/etc
chmod 600 *config
Add the required fields of LDAP to the gerrit.config: (the password is stored under secure.config and is set also in the initialization script that you just did
[ldap]
server = ldap://135.248.16.241
username = CN=gerrit2,OU=CloudEnaUsers,DC=alucloud,DC=local
accountBase = dc=alucloud,dc=local
groupBase = ou=Groups,dc=alucloud,dc=local
referral = follow
groupPattern = (&(objectClass=group)(member=${distinguishedName}))
accountFullName = cn
accountMemberField = memberOf
accountEmailAddress = mail
sslVerify = false
accountScope = subtree
accountPattern = (&(objectClass=person)(sAMAccountName=${username}))
Start gerrit

time /opt/gerrit2/bin/gerrit.sh restart

Tail the error_log
   tail -f /opt/gerrit2/logs/error_log