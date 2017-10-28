# Capistrano tasks

* mysync:upload_code - upload code (app/controllers, app/models/, lib/, ..)
* mysync:upload_views - upload app/views


## Custom tasks

* place custom tasks in folder `tasks/capistrano`

# Upload code

Upload changed code without creating a new release.

```
cap production mysync:update_code
```

It will upload files from app/, lib/ and other folders to the current release directory on the server.

# Upload config files

```
cap production deploy:copy_config_files
```


# Show maintenance page while deploying

```
cap production deploy:web:disable
cap production deploy:web:enable
```

* config/deploy.rb

```
#
before "deploy", "deploy:web:disable"
after "deploy", "deploy:web:enable"

```

