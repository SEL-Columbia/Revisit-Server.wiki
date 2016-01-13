# Deployment via Capistrano

Automated deployments are accomplished using [Capistrano 3](http://capistranorb.com/), a reasonably simple and flexible task runner written in Ruby.

## Installing Capistrano
In order to deploy using Capistrano, you'll need to install the necessary ruby gems. We assume you have Ruby 2.* and [Ruby Gems](https://rubygems.org/) installed on your local machine. Depending on your permissions, you may need to sudo the gem installs:

```
$ gem install capistrano
$ gem install capistrano-npm
```

Now you should have Capistrano and the Capistrano-NPM extension available. The NPM extension helps out by pulling in the node dependencies on the server during deployment.

## Configuring for Deployment
You'll need to have access for the box to which you'll be deploying. Access is granted via SSH, so in order to deploy your public key needs to be added to the list of authorized keys for the deployment user (in our case, the deployment user is 'web' on the staging box).

## General Structure
Capistrano stores deployment-related files in the `config` dir in the root of the project. It breaks up deployment definitions into a main task file, `deploy.rb`, and individual configuration files for each environment. In our case, in `config/deploy` we have a `staging.rb` and a `production.rb`. At the time of this writing, only staging was in use.

## Usage
You can run Capistrano tasks at the command line in the following format:

```
$ cap [environment] [task]
```

Once the code base you wish to deploy is committed and tested, you can deploy to the desired environment using the `deploy` task:

```
$ cap staging deploy
```

If you wish to deploy from a specific branch, you should specify the branch name as an environment variable:

```
$ BRANCH=some-branch cap staging deploy
```

## Starting and Stopping the server
Whenever code is deployed, the server will automatically be restarted. You can manually start, stop, or restart the server from using the provided Capistrano tasks:

```
$ cap staging node:start

$ cap staging node:stop

$ cap staging node:restart
```

## Building (or re-building) the quadtree index
The quadtree index is stored in a separate mongo collection, appropriately named 'facilities_quadtree'. Rebuilding the index should not normally be necessary, but in case the need does arise it can be accomplished via the `setup:db:build_index` task. This task runs a script present on the server which forces a rebuild of the quadtree index collection. Be aware that the process can take quite a while, and will cause the Revisit app to become unresponsive while it is rebuilding.