# Deployment


## Prerequisites
- Create virtual host / server on Apache/Nginx before deployment. 

If you are using Nginx web server and Passenger, read [this](https://gist.github.com/maxivak/1c4034f118aa26b7daa9) to setup a server for Rails app.

## Overview
- Setup capistrano v3
- Setup shared folder
- Deploy


Our application will be located at '/var/www/apps/mysite'.
We will use [capistrano v3](https://github.com/capistrano/capistrano) for deploying.

## Capistrano

Edit `config/deploy.rb`:
```ruby

#
set :deploy_user, 'myrvmuser'


# IP of your server
role :app, %w{123.45.67.99}
role :web, %w{123.45.67.99}
role :db,  %w{123.45.67.99}

```

edit `config/deploy/production.rb`:
```ruby
set :application, "mysite" # app in '/var/www/apps/mysite'
set :rails_env, 'production'
set :branch, 'production'

server '11.22.33.44', user: 'myrvmuser', roles: %w{web}, primary: true
set :deploy_to, "/var/www/apps/#{fetch(:application)}"


set :ssh_options, {
    forward_agent: true,
    user: 'myrvmuser'
}

```

Find more features for deployment [here](https://github.com/maxivak/deploy-rails-capistrano3).

## Shared folder

### config files
Some files and folders should be shared. Like 'config/database.yml' or 'log/'.


###
Some files and folders should not be overwritten by local version of app.
If OptimaCMS is used than files in 'app/views' folder can be edited by web site administrator on server.
We should prevent overwriting such files by our local version while we should allow

Specify such files in `config/deploy.rb`:
```ruby

set :linked_dirs, fetch(:linked_dirs, []).push('bin', 'log', 'tmp/pids', 'tmp/cache', 'tmp/sockets', 'vendor/bundle')
set :linked_dirs, fetch(:linked_dirs) + %w{public/system public/img public/uploads app/views}
set :linked_files, fetch(:linked_files, []).push("config/environments/#{fetch(:stage)}.rb", 'config/database.yml', 'config/secrets.yml')

set :config_dirs, %W{config config/environments/#{fetch(:stage)} public/system public/uploads public/img}
set :config_files, %w{config/database.yml config/secrets.yml}
set :config_files, fetch(:config_files, []).push("config/environments/#{fetch(:stage)}.rb")

```
