Synchronize data stored on the remote server with data storage (Git repo).


*Problems*:
* After deployment, data on the server can be changed. We want to get that data and to not lose data after next deployment.


Application files on a server can be divided as:
* application core - code (models, libs, configs). Usually maintained by developer and uploaded to server;
* application data that can be changed by site administrator on the server (can be assets/css/js files, views haml/erb/html, etc);
* user data - files uploaded by site users.



*Scenarios*:
* deploy code from local project to server
* developer changes app data in local project and upload app data to remote repo and apply changes to server (from admin area)
* webmaster(admin) changes data on site. Then from Admin area save changes to remote repo. Developer can get changes from remote repo.





## Setup 

```
module Deploy
  class AppSettings

    REPO_APP_CORE = "ssh://git@github.com/gex/temp-site-tpl.git"
    REPO_APP_SITE_DATA = "ssh://git@github.com/temp-site-tpl-data.git"

    # dirs to sync
    SITE_APP_DATA_DIRS = %W{app/assets app/views}

    # dirs not to sync
    SITE_USER_DATA_DIRS = %W(public/system public/uploads public/img)

  end
end
```


* run capistrano task
```
cap production deploy:sync:setup_app_data
```

this will
* create directory `repo-data` on server in the base folder of the application



* edit file '.rsync_ignore' - include files to be ignored



## Deploy from local project to server

### Deploy code from local project to server

```
cap production deploy
```

Dirs specified in SITE_APP_DATA_DIRS and    SITE_USER_DATA_DIRS will not overwritten after deploy. These dirs are pointed to corresponding dirs in shared folder on the server.


### Deploy application data from local project to server

Scenario 1:
* developer changes app data in local project
* developer uploads app data to server

```
cap production deploy:sync:upload_app_data
```

This will 
* commit current changes on server to the app data repo
* copy application data from local project to server by overriding files on server
* commit and push changes to remote repo with app data by running rake task on server
```
RAILS_ENV=production rake sync:appdata:server_save
```
* restart Rails application


Scenario 2:
* developer changes app data in local project
* developer deploy app data to remote repo and apply changes to server (from admin area)


## Get app data changes from remote repo to server

* run rake task on server or go to Admin area -> Deploy page
```
RAILS_ENV=production rake sync:appdata:server_pull
```

## Get app data changes from server to local project

Scenario:
* webmaster(admin) changes data on site
* Webmaster saves changes to remote repo

from admin area - go to Maintenance -> Deploy

or run rake task on server
```
RAILS_ENV=production rake sync:appdata:server_save
```


* Developer can get changes from remote repo to local project


run rake task
```
rake sync:appdata:local_pull
```

This will
* create temporary folder `tmp/repo-data` in local project
* git pull from remote repo to `tmp/repo-data`
* copy all files from repo-data to the project

