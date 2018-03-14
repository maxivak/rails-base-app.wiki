# Capistrano tasks

## Deploy

* Upload config files
```
cap production deploy:copy_config_files
```

## Sync application data
[deprecated]
* mysync:upload_code - upload code (app/controllers, app/models/, lib/, ..)
* mysync:upload_views - upload app/views


## Custom tasks

* place custom tasks in folder `tasks/capistrano`

# Restart application on server

```
cap production deploy:restart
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

