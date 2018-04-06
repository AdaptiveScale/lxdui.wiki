# lui - the cli for lxdui

In version 2.0 of LXDUI a new CLI was introduced to aid in the configuration and management of the application.  The CLI was abbreviated to **lui** (we hate typing long commands :)) form the original **lxdui** to keep it more in line with the lxc, and lxd command set.

The CLI has five (5) primary functions.
1) Application initialization - **init**
2) Application lifecycle management - **start, stop, restart, status**
3) Configuration Management - **config** 
4) Certificate Management (SSL) - **cert**
5) User Management - **user**

## CLI Commands
`lui init` --  #configures lxdui upon first use - admin password, generate certs

`lui start` --  #start the app and display the endpoint URL <http://hostname:port> 

`lui stop` --  #stop the app

`lui restart` --  #restart the app

`lui status` --  #show the pid and the http endpoint for the UI <http://hostname:port> 

`lui config show` --  #print out running config to console

`lui config set -c <path_to_conf_file>` --  #use external conf file

`lui config set <key> <value>` --  #set the value for a configuration key

`lui cert add ` --  #add existing certs from file path

`lui cert create` --  #generate new SSL certs (overwrite old files)

`lui cert list` --  #list SSL certs

`lui cert delete` --  #remove SSL certs

`lui user add -u <username> -p <password>` --  #create a new user that can access the UI

`lui user update -u <username> -p <password>` --  #the user specified in lxdui.admin.user can't be deleted

`lui user delete -u <username>` --  #remove a user from the auth file

`lui user list` --  #list the users in the auth file
