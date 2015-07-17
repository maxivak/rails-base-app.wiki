# Deployment



## Overview
- Architecture
- Repositories
- Setup capistrano v3
- Setup shared folder
- Deploy init
- Deploy


Our application will be located at '/var/www/apps/mysite'.
We will use [capistrano v3](https://github.com/capistrano/capistrano) for deploying.

## Architecture

We have
- local (development) version of app
- server where the the site will be installed
- git server to store repository

Git server can be the same server we are deploying to or Github can be used.

**Server:**
- app is located in folder `/var/www/apps/mysite/`
- `/var/www/apps/mysite/public/` - entry point for the site for Nginx (with Passenger)
- `/var/www/apps/mysite/shared/` - shared folder
- `/var/www/logs/` - Nginx logs for the site

**Repository:**
- branch `master` - development version
- branch `production` - deployment will be from this branch
- branch `production-shared` - shared data that can be syncing with the server



## Prerequisites
- Create virtual host / server on Apache/Nginx before deployment. 

If you are using Nginx web server and Passenger, read [this](https://gist.github.com/maxivak/1c4034f118aa26b7daa9) to setup a server for Rails app.

## Repositories

Create a repository from which app will be deployed.
It can be on Github, your server with git, or it can be placed on the same server where the app is located.

Create branch 'production' from 'master':
```bash
git checkout -b production
```

Create empty branch 'production-shared':
```bash
git checkout --orphan production-shared
```

Add remote repository to you local git:
```bash
git remote add origin ssh://myserver.com/repos/reponame.git
```


## Capistrano

### basic setup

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


### shared files/directories
Some files and folders should be shared. 
These are config files (like 'config/database.yml' or 'log/') or files/folders which should not be overwritten by local version of app.

If OptimaCMS is used than files in 'app/views' folder can be edited by web site administrator on server.

We should prevent overwriting such files by our local version while deploying. Also we should be able to update that files from the local version of app.

Specify such files and folders in `config/deploy.rb`:
```ruby
# Add necessary files and directories which can be changed on server.
my_config_dirs = %W{config config/environments/#{fetch(:stage)}}
my_app_dirs = %W{public/system public/uploads public/img app/views}
my_config_files = %W{config/database.yml config/secrets.yml config/environments/#{fetch(:stage)}.rb }


# do not change below
set :linked_dirs, fetch(:linked_dirs, []).push('bin', 'log', 'tmp/pids', 'tmp/cache', 'tmp/sockets', 'vendor/bundle')
set :linked_dirs, fetch(:linked_dirs) + my_config_dirs+my_app_dirs
set :linked_files, fetch(:linked_files, []) + my_config_files

set :config_dirs,  my_config_dirs+my_app_dirs
set :config_files, my_config_files

```


## Deploy init


### Setup shared folder on server
on server:
```bash
cd /var/www/apps/mysite
mkdir shared
cd shared

git init
git checkout -b production-shared
git remote add origin ssh://myserver.com/repos/reponame.git
```

### Push to git
First, commit your changes:
```bash
git checkout master
git add -all
git commit -m "my changes"
```

Merge branch 'production' and push to the remote git server:
```bash
git checkout production
git merge master

git push origin production
```

return back to master branch:
```
git checkout master
```

### Copy config files
```bash
cap production deploy:copy_config_files
```




## Deploy

## Sync shared data
