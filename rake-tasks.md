# Rake tasks

! IMPORTANT! Rake tasks are placed in folder `tasks/`

* it is defined in Rakefile

```
require_relative 'config/application'

# load tasks from folder 'tasks'
Rake.add_rakelib 'tasks'

Rails.application.load_tasks

```