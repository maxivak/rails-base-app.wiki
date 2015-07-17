# Deployment


## Prerequisites
- Create virtual host / server on Apache/Nginx before deployment. 

If you are using Nginx web server and Passenger, read [this](https://gist.github.com/maxivak/1c4034f118aa26b7daa9) to setup a server for Rails app.

## Overview
- Init on server
- Setup shared folder
- Deploy


Our application will be located at '/var/www/apps/mysite'.
We will use [capistrano v3](https://github.com/capistrano/capistrano) for deploying.

## Init on server
