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
Now that Capistrano is installed locally, you'll need to have proper server access for the box to which you'll be deploying. Access is granted via SSH.
