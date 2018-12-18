# Site editing

Edit site in admin mode.
When admin is logged in in admin area, you can open site and it ass some options to edit site in context.

## Links to edit for a block

* when hover a block of content, context menu appears with links to edit template and other data.


### Links to edit data for a block

* each template can have related data

* edit file in `__name__.meta.yml` app/views folder 
```

links:
  -
    title: "Description"
    path: "/news/#{row.id}/edit"

  -
    title: "Description"
    path: "/news/#{row.id}/edit"

```