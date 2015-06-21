## Config

set secrets, db user and password
```ruby
# config/secrets.yml


development:
  secret_key_base: YourKeyHere

  db: my_cms_tpl
  db_user: root
  db_password:

test:
 ..
beta:
 ..
  admin_pwd: betapass

production:
  ..


```


## General

set your app name

```ruby
# config/application.rb

    #
    config.SITE_NAME = 'myapp'
    config.redis_prefix = 'myapp'

```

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