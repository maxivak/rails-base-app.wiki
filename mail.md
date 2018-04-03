# Mail

## Setup mail


* secrets.yml
```
production:
  ...
  smtp:
    host: 'mysite.com'
    default_from: 'notify@mysite.com'
    address: 'mail.mysite.com'
    port: 587
    domain: 'mail.mysite.com'
    authentication: 'plain'
    user: "notify@mysite.com"
    password: "mypwd"
    authentication: 'login'
    enable_starttls_auto: true
    openssl_verify_mode: 'none'

```



## Mailer

* read http://guides.rubyonrails.org/action_mailer_basics.html