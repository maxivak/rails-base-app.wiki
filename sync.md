Synchronize data stored on the remote server with data storage (Git repo).

Data may include: 
* files stored on the server like images, files uploaded by users, etc.
* assets like css files
* views like haml/erb/html files


After deployment, data on the server can be changed. We want to get that data and do not lose data after next deployment.


Application files on a server can be divided as:
* application core - code (models, libs, configs). Usually maintained by developer and uploaded to server;
* application data that can be changed by site administrator on the server;
* user data - files uploaded by site users.


Scenarios
* deploy code from local project to server
* developer changes app data in local project and deploy app data to remote repo and apply changes to server (from admin area)
* webmaster(admin) changes data on site. Then from Admin area save changes to remote repo. Developer can get changes from remote repo.




Main features:
* Get data from the server and upload it to remote Git repo.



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



## Deploy code from local project to server

```
cap production deploy
```

## Deploy application data from local project to server

Scenario:
* developer changes app data in local project
* developer deploy app data to remote repo and apply changes to server (from admin area)



## Get app data changes from server to local project

Scenario:
* webmaster(admin) changes data on site
* Webmaster saves changes to remote repo

from admin area:

or run rake task


* Developer can get changes from remote repo to local project

run rake task



## Sync data with remote git repository

