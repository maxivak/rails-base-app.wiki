# Config

* `config/optimacms.yml`

```
default: &default
  main_namespace: ''
  admin_namespace: 'admin'
  files_dir_path: 'img'

development:
  <<: *default

  metadata:
    backup_dir_base: "/path/to/metadata"


test:
  <<: *default

production:
  <<: *default

  metadata:
    backup_dir_base: "/path/to/metadata"


```


* config/initializers/optimacms.rb
```
Optimacms.config do |c|
  c.main_namespace = ''
  c.admin_namespace = 'admin'
  c.files_dir_path = 'img'

end

```

# General settings

* config/initializers/preferences.rb

* site name
```
Rails.application.config.SITE_NAME = 'myapp'
```


# Sessions

* [Session store](setup-sessions)
