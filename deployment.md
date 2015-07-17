# Deployment


## Prerequisites
Create virtual host / server on Apache/Nginx before deployment. 
Read [this] to setup a Rails app using Passenger and Nginx.

## Overview
- Init on server
- Setup shared folder
- Deploy


Our application will be located at '/var/www/apps/mysite'.
We will use [capistrano v3](https://github.com/capistrano/capistrano) for deploying.

## Init on server
