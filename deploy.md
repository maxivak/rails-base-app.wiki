
# Overview
- Architecture
- Setup
- Deploy
- Sync application data


# Architecture

## Application data

Application data can be divided as:
* code - files with code (models, libs). Stored in git repo. Maintained by developer and uploaded to server. Cannot be changed on the server directly.
* database - data in mysql.
* config - files with settings.
* content. Can be changed on the server. Includes:
  * text files for pages/templates content, views.
  * assets - CSS, JS files.
  * images - as part of site design.
* user data - files uploaded by site users.


Storages for application data:
* local - directory on the disk
* Git repository
* File storage accessible by SSH


* Read more about [application data](appdata)



## Sync app data

Synchronize data stored on the remote server with data storage.

*Problems*:
* After deployment, data on the server can be changed. We want to get that data and to not lose data after next deployment.



*Scenarios*:
* deploy code from local project to server
* developer changes app data in local project and upload changes to remote repo.
* developer (or webmaster) applies changes to server (from Admin Area).
* webmaster (site administrator) changes data on site.
* webmaster saves changes to remote repo from Admin Area.
* developer can get changes from remote repo to local project.



# Setup

## Repositories

* create Git repositories
    * for application core data (code) - github.com/temp-site-tpl.git
    * for application user data - github.com/temp-site-tpl-data.git"
* create storages acessible by SSH
    * usually used to store images, binary files.



## Deploy config

* edit `config/deploy.rb`

* specify directory which will be shared and not to be overwritten after deploy
```
# APP SETTINGS

SHARED_DIRS = %W{public/system app/views public/uploads public/img }


```

These dirs are pointed to corresponding dirs in shared folder on the server.



## Appdata Config

* Settings for content repositories

* we will have 3 storages for site content
   * for code - git repo "ssh://git@github.com/myuser/site.git"
   * for views - git repo "ssh://git@github.com/myuser/site-data.git"
   * for images - ssh storage "myuser@mystorage.com:/data/mysite/repo-images"
   * for uploads (public/uploads) - ssh storage "myuser@mystorage.com:/data/mysite/repo-uploads"

* edit file `config/appdata/appdata.yml`
```

default: &default
  code:
    storage:
      remote_repo: "ssh://git@github.com/myuser/site.git"



development:
  <<: *default


  content:

    -
      name: "views"

      dirs:
        - app/assets
        - app/views


      storage:
        type: git
        remote_repo: "ssh://git@github.com/myuser/site-data.git"
        local_repo_dir: "/path/to/project/temp/prod/repo-data"
        remote_repo_ssh_key: "/path/to/key/id_rsa"


    -
      name: "images"

      dirs:
        - public/img

      exclude:
        - tmp


      storage:
        type: ssh
        host: "mystorage.com"
        ssh_port: 22
        path: "/data/mysite/repo-images"
        ssh_user: "myuser"
        ssh_key: "/path/to/key/id_rsa"


    -
      name: "uploads"

      dirs:
        - public/uploads


      storage:
        type: ssh
        host: "mystorage.com"
        ssh_port: 22
        path: "/data/mysite/repo-uploads"
        ssh_user: "myuser"
        ssh_key: "/path/to/key/id_rsa"





production:
  <<: *default

  content:
    -
      name: "views"

      dirs:
        - app/views
        - app/assets


      storage:
        type: git
        remote_repo: "ssh://git@github.com/myuser/site-data.git"
        local_repo_dir: "/path/to/site/temp/prod/repo-data"
        remote_repo_ssh_key: "/path/to/key/id_rsa"


    -
      name: "images"

      dirs:
        - public/img

      exclude:
        - tmp


      storage:
        type: ssh
        host: "mystorage.com"
        ssh_port: 22
        path: "/data/mysite/repo-images"
        ssh_user: "myuser"
        ssh_key: "/path/to/key/id_rsa"


      -
        name: "uploads"

        dirs:
          - public/uploads


        storage:
          type: ssh
          host: "mystorage.com"
          ssh_port: 22
          path: "/data/mysite/repo-uploads"
          ssh_user: "myuser"
          ssh_key: "/path/to/key/id_rsa"



```

see Examples for more examples.


## init

* run capistrano task to initialize server
```
cap production deploy:appdata:setup
```

which will
  * create necessary directories on server for each content storages defined in appdata.yml




# Deploy code

* deploy config files to server
```
cap production deploy:copy_config_files
```

* deploy code
```
cap production deploy
```

! NOTE !
Dirs specified in `SHARED_DIRS` (in deploy.rb) will not be deployed.


# Sync app data


## Upload content changes from local project to server


Scenario:
* developer changes app data in local project
* developer uploads changes from local project to remote repo
* webmaster gets changes from remote repo to the site on server


Steps:

* upload changes from local project to remote repo for content 'views' (see appdata.yml)

```
RAILS_ENV=development rake appdata:save['CONTENT_NAME']
```

for example, for content 'views' run:
```
RAILS_ENV=development rake appdata:save['views']
```


* update app data on server from remote repo

three options to do this:

* run capistrano task from local project:
```
name=CONTENT_NAME cap production deploy:appdata:server_update
```
which runs rake task `rake appdata:update` on production server.


* or run rake task on server
```
RAILS_ENV=production rake appdata:update['CONTENT_NAME']
```

* or run from Admin Area: System -> App data -> select the corresponding content and click "Get"


* restart Rails application on server if needed



## Get content changes from server to remote storage

Scenario:
* webmaster changes data on site on server
* webmaster saves changes from server to remote repo
* developer can get changes from remote repo to local project



Steps:


* save changes from server to remote repo

* (option1). run capistrano task from local project:
```
name=CONTENT_NAME cap production deploy:appdata:server_save
```


* (option2). or run rake task on server
```
RAILS_ENV=production rake appdata:save['CONTENT_NAME']
```

* (option3). or run from Admin Area: System -> App data -> select corresponding content and click "Save"


* get changes from remote repo to local project
```
RAILS_ENV=development rake appdata:update['CONTENT_NAME']
```




# Examples

## Git Storage for `app/views`

We will store views (app/views) and assets (app/assets) in git repo.


* Setup

* create Git storage for storing views and assets - `ssh://git@github.com/myuser/site-data.git`


* edit config `config/appdata/appdata.yml`:

```

development:
  <<: *default

  content:
    -
      name: "views"

      dirs:
        - app/views
        - app/assets


      storage:
        type: git
        remote_repo: "ssh://git@github.com/myuser/site-data.git"
        local_repo_dir: "/path/to/site/temp/repo-data"
        remote_repo_ssh_key: "/path/to/key/id_rsa"

    # ... other contents


production:
  <<: *default

  content:
    -
      name: "views"

      dirs:
        - app/views
        - app/assets


      storage:
        type: git
        remote_repo: "ssh://git@github.com/myuser/site-data.git"
        local_repo_dir: "/path/to/site/temp/prod/repo-data"
        remote_repo_ssh_key: "/path/to/key/id_rsa"

    # ... other contents

```

Storage:
* remote_repo - Git repo
* local_repo_dir - path to directory for local cache
* remote_repo_ssh_key - ssh key (private key) used to access git repo



Operations:


* init storage
```
cap production deploy:appdata:setup
```
this will
  * create local directory ('local_repo_dir') and init git repo in it


* save changes from local project to remote repo
```
RAILS_ENV=development rake appdata:save['views']
```

this will
  * setup local cache: create directory 'local_repo_dir' and init git repo
  * copy files ('dirs' option in content configs) from local project to the 'local_repo_dir'
  * git commit in the local repo
  * git push to the remote repo



* get changes from the remote repo to the production server

```
name=views cap production deploy:appdata:server_update
```


* save changes from the production server to the remote repo

```
name=views cap production deploy:appdata:server_save
```

this will
  * `git pull` from remote git repo to local dir `local_repo_dir`
  * copy files (rsync or copy) from the site folders (`dirs` option for content) to the local cache (directory `local_repo_dir`)
  * `git commit` in the local git repo
  * `git push` from local git repo to remote repo



* get changes from remote repo to local project
```
RAILS_ENV=development rake appdata:update['views']
```

This will
  * setup local cache: create folder for local cache `local_repo_dir` and init git repo
  * git pull from remote repo
  * copy all files from local cache to the project (including directories specified by `dirs` option)






## Storage for uploads

* Sync data stored in public/uploads folder.

* Remote storage:
   * it assumes that we have a storage accessible by SSH: 'mystorage.com:/data/repo-uploads'.




* `config/appdata/appdata.yml`:

```

production:
  <<: *default

  content:

    -
      name: "uploads"

      dirs:
        - public/uploads

      exclude:
        - tmp


      storage:
        type: ssh
        host: "mystorage.com"
        ssh_port: 22
        path: "/data/repo-uploads"
        ssh_user: "myuser"
        ssh_key: "/path/to/key/id_rsa"
        #ssh_password: "mypwd"


```



Storage:
* host - server name
* ssh_port - ssh port. by default, 22
* path - path on the remote storage
* ssh_user - ssh username
* ssh_password - ssh password
* ssh_key - path to ssh key (private key) used to access storage


* use ssh_key or ssh_password.


Operations:


* init
```
cap production deploy:appdata:setup
```


* save files from local project to the remote storage
```
RAILS_ENV=development rake appdata:save['uploads']
```

this will
  * rsync files from local project to the remote storage



* get files from the remote storage to the server

```
name=uploads cap production deploy:appdata:server_update
```




* save files from the server to the remote storage

```
name=uploads cap production deploy:appdata:server_save
```



* get files from the remote storage to local project
```
RAILS_ENV=development rake appdata:update['uploads']
```

