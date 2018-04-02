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



## Your controller

To use OptimaCMS features in controller and views add this:

```
class MyController < SiteBaseController

  include ::Optimacms::Mycontroller
  ::ActionController::Base.helper Optimacms::Engine.helpers

  def myaction
...
  end

..

end

```

## Custom code in controller
* use special method in your controller `before_page_render`
* it will be invoked AFTER CMS processed the page and BEFORE rendering page
```
class ApplicationController < ActionController::Base

...
  ### callbacks for CMS
  def before_page_render
    set_locale

  end


  def set_locale
    @lang = params[:lang] || 'en'
    params[:lang] ||= @lang

    # set locale
    I18n.locale = @lang.to_sym

  end


```

# issues

## A copy of Optimacms::Mycontroller has been removed from the module tree but is still active!

* add these lines to controller
```
  include ::Optimacms::Mycontroller
  ::ActionController::Base.helper Optimacms::Engine.helpers

```