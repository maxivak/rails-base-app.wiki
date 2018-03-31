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

# Sessions

* [Session store](setup-sessions)
