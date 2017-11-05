# Notify to Slack

* secrets.yml
```

production:
  ...

  slack:
    general:
      webhook_url: "https://hooks.slack.com/hook_code"
      channel: "#mychannel"
      username: "myuser"

```


* send notification about your event occurred:
```
Notify::NotifyGeneralService.notify_event("event text")
```

or include request info
```
Notify::NotifyGeneralService.notify_event("event text", request)
```
where request - is HTTP request 