There are several convenient Capistrano tasks included that aim to simplify setting up a new server and performing various actions remotely. In order to run these tasks, you'll need password-less ssh access to the server via a user with sudo powers.

### Setup a Local Environment
The first step is to [set up your local environment](https://github.com/SEL-Columbia/Revisit-Server/wiki/Setting-Up-a-Local-Environment). Once you're set up, you should be able to perform the following tasks via Capistrano. These tasks assume you have the correct configuration defined in your Capistrano environment files (in `/config/deploy/`).

### Provisioning a New Server
To provision a new Ubuntu (or other debian?) box, you can run the setup:provision task.

```
$ cap [environment] setup:provision
```

The provision task will install the necessary packages, generate the necessary directories, set permissions, and create the initial database users. **After the server has been provisioned, you'll need to change all of the default users' passwords.** The following database users are created:

- **userAdmin**: a user with privileges to manage all database users
- **revisit**: a user with read/write access to the Revisit-specific databases/collections
- **backup**: a user with privileges to create snapshots of the database

### Generate DB Config file
After the database credentials have been changed, you can generate the application's DB config file. This config corresponds to the 'revisit' user created during provisioning.

```
$ cap [environment] setup:db:config
```

You'll be asked for the database (defaults to 'sel'), the user (defaults to 'revisit'), and the password. The generated file will then be uploaded to the correct location on the server.

### Generate DB Backup Script
At present, the default DB backup method is to use mongoimport to create daily snapshots via cron. This script corresponds to the 'backup' user created during provisioning. To generate the script:

```
$ cap [environment] setup:db:snapshots
```

You'll be asked for the user (defaults to 'backup'), and the password. The generated file will then be uploaded to the correct location on the server. **The generated snapshots are located in `/var/db_snapshots/`.**


### Generate Upstart Script
Upstart is used to run the application as a daemon and ensures that the application launches on system startup. The following task will generate the upstart script and place it on the server:

```
$ cap [environment] setup:upstart
```

### Starting and Stopping the Server
Whenever code is deployed, the server will automatically be restarted. You can manually start, stop, or restart the server using the provided Capistrano tasks:

```
$ cap [environment] node:start

$ cap [environment] node:stop

$ cap [environment] node:restart
```

### TODO
- nginx configuration
- enable mongo authentication
- remove unnecessary files after deployment