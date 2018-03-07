# Controllers


## SiteBaseController

* SiteBaseController - base controller for pages processed by CMS

* add your custom code to SiteBaseController controller


```
# app/controllers/site_base_controller.rb

class SiteBaseController  < BaseController


  ### custom for application
  before_filter :my_before_page_render


  def my_before_page_render
    # so smth here

  end


end

```

this code  will work for all pages - both text pages and pages with your controller.
