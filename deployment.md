# Deployment


## Prerequisites
- Create virtual host / server on Apache/Nginx before deployment. 

If you are using Nginx web server and Passenger, read [this](https://gist.github.com/maxivak/1c4034f118aa26b7daa9) to setup a server for Rails app.

## Overview
- Capistrano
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


Find more features for deployment [here](https://github.com/maxivak/deploy-rails-capistrano3).
