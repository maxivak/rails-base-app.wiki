# CMS Metadata

* Metadata information consists of meta information about pages and templates, like URLs of pages, filenames for templates. It doesn't include content of templates.


# Setup metadata

* storage for metadata backups
* set Optimacms.backup_metadata in initializer 'config/initializers/optimacms.rb'
```
Optimacms.backup_metadata = {
    dir_base: "/path/to/backups/mysite/metadata"
  }
```

* or create file 'config/optimacms.yml' with settings depending on the environment


# Create backup of metadata

* from admin area:
  * go to System -> Metadata -> click Backup.
  * see a new archive in the list below
  * download archive



# Sync metadata

