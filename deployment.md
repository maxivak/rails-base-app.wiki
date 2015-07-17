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

edit `condig/deploy/production.rb`:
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
