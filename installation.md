# Requirements

* yarn
* mysql
* Redis
* Elasticsearch (optional)


## Git

edit `.gitignore` to include folders and files you don't want to have in remote repository.

## Secrets.yml

create secrets.yml and set:
- secret_key_base - random string
- db connection (db, db_user, db_password)
- http authentication if you want to close this version by password (admin_pwd)


```yaml
# config/secrets.yml


development:
  secret_key_base: YourKeyHere
  devise_secret_key: another_key_for_devise

  db: my_cms_tpl
  db_user: root
  db_password:

test:
 ..
beta:
  secret_key_base: YourKeyHere
  devise_secret_key: another_key_for_devise

  admin_pwd: betapass
  db: test_my_cms_tpl
  db_user: root
  db_password:


production:
  secret_key_base: YourKeyHere
  devise_secret_key: another_key_for_devise

  db: my_cms_tpl
  db_user: root
  db_password:



```

* secret keys can be generated with:
```bash
rails secret
```


## Import database dump

* load MySql database dump from file `__db/init.sql`

```
rake optimacms:install:import_db
```

* load dump from custom sql file

```
filename=path/to/my/file.sql rake optimacms:install:import_db
```

! NOTE ! it will delete existing data in the database.


## General settings

set your app name

```ruby
# config/application.rb

    #
    config.SITE_NAME = 'myapp'
    config.redis_prefix = 'myapp'

```


## Change admin password

* change password for existing user or create a new user with a password
```
rake optimacms:install:set_admin_user['myadmin@gmail.com','new_pwd']
```


* change password for user 'admin@example.com'
```
rake optimacms:install:set_admin_user['admin@example.com','newpassword']
```


## bundle install

run 
```
bundle install
```


and
```bash
yarn install
```



## Precompile assets

```bash
bundle exec rails webpacker:compile
```

or 
```bash
rails assets:precompile
```


## Run site

Access site in development:
```
http://localhost:3000
```

admin area:
```
http://localhost:3000/admin
```



## Deployment

* edit `config/deploy.rb` and files in `config/deploy`.

* Read [this](deploy) about deployment.


## Application data

Sync app data with remote storages - read [deploy](deploy#sync-application-data)




## Locale

Set default locale, time zone


```ruby
# config/initializers/locale.rb


Rails.application.config.time_zone = 'Europe/Kiev'

#Rails.application.config.i18n.enforce_available_locales = false
I18n.enforce_available_locales = false

#config.i18n.load_path += Dir[Rails.root.join('config', 'locales', '*.{rb,yml}').to_s]
#I18n.load_path += Dir[Rails.root.join('lib', 'locale', '*.{rb,yml}')]

I18n.default_locale = :en

```





