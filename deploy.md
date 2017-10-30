
# Overview
- Architecture
- Repositories
- Setup capistrano v3
- Shared data
- Deploy init
- Deploy
- Sync application data


# Architecture

## Application data

Application data can be divided as:
* code - files with code (models, libs). Stored in git repo. Maintained by developer and uploaded to server. Cannot be changed on the server directly. 
* config - files with settings.
* content. Can be changed on the server. Includes:
  * text files for pages/templates content, views. 
  * assets - CSS, JS files. 
  * images - as part of site design.
* user data - files uploaded by site users.
* database - data in mysql.


## Repositories


# Deploy

## Deploy code

* deploy config files to server
```
cap production deploy:copy_config_files
```

* deploy code
```
cap production deploy
```

# Sync Content

Synchronize data stored on the remote server with data storage (Git repo).


*Problems*:
* After deployment, data on the server can be changed. We want to get that data and to not lose data after next deployment.





*Scenarios*:
* deploy code from local project to server
* developer changes app data in local project and upload app data to remote repo and apply changes to server (from admin area)
* webmaster(admin) changes data on site. Then from Admin area save changes to remote repo. Developer can get changes from remote repo.





## Setup 

* create two repositories 
    * for application core data - github.com/temp-site-tpl.git
    * for application user data - github.com/temp-site-tpl-data.git"

* edit file `config/appdata/appdata.yml`

```
default: &default
  repo_app_core: "ssh://git@github.com/temp-site-tpl.git"
  repo_app_site_data: "ssh://git@github.com/temp-site-tpl-data.git"

  repo_app_data_dir_name: "repo-data"
  repo_app_data_dir_base: "tmp"

  # dirs to sync
  site_app_data_dirs:
    - app/assets
    - app/views

  # dirs not to sync
  site_user_data_dirs:
    - public/system
    - public/uploads
    - public/img


development:
  <<: *default
  repo_app_data_dir_base: "tmp"


production:
  <<: *default
  repo_app_data_dir_base: "../.."


```


* run capistrano task to initialize server
```
cap production deploy:appdata:setup
```

this will
* create directory `repo-data` on server in the base folder of the application


Settings:
* file '.rsync_ignore' - include files to be ignored


* Capfile

add this line at top

```
﻿# appdata settings
require_relative 'config/appdata/appdata_settings'

```

* Rakefile

add this line at top

```
﻿# Add your own tasks in files placed in lib/tasks ending in .rake,
# for example lib/tasks/capistrano.rake, and they will automatically be available to Rake.

require_relative 'config/application'

# appdata settings
require_relative 'config/appdata/appdata_settings'

```


## Deploy from local project to server

### Deploy code from local project to server

```
cap production deploy
```

Dirs specified in SITE_APP_DATA_DIRS and SITE_USER_DATA_DIRS (in appdata.yml) will not overwritten after deploy. These dirs are pointed to corresponding dirs in shared folder on the server.


### Deploy application data from local project to server

Scenario:
* developer changes app data in local project
* developer uploads app data from local project to remote repo

```
RAILS_ENV=development rake appdata:save
```

* update app data on server from remote repo

```
cap production deploy:appdata:server_update
```

which
* commit current changes on server to the remote repo
* copy application data from local project to server by overriding files on server
* commit and push changes to remote repo with app data by running rake task on server
```
RAILS_ENV=production rake appdata:save
```

* or update app data from Admin Area -> Deploy page -> Get changes which runs rake task
```
RAILS_ENV=production rake appdata:update
```

* restart Rails application on server




## Get app data changes from remote repo to server

* go to Admin area -> Deploy and click "Get changes"

* OR run rake task on server
```
RAILS_ENV=production rake appdata:update
```

* OR run capistrano task from local project
```
cap production deploy:appdata:server_update
```
which run `rake appdata:update` on the server



## Get app data changes from server to local project

Scenario:
* webmaster(admin) changes data on site on server
* Webmaster saves changes from server to remote repo

from admin area - go to Maintenance -> Deploy

or run rake task on server
```
RAILS_ENV=production rake appdata:save
```

or run capistrano task on the local project
```
cap production deploy:appdata:server_save
```




this will copy changes from the server to the git storage on server (repo-data), and then push to the remote repo.


* Developer can get changes from remote repo to local project


run rake task
```
rake appdata:update
```

This will
* create temporary folder `tmp/repo-data` in local project
* git pull from remote repo to `tmp/repo-data`
* copy all files from repo-data to the project

