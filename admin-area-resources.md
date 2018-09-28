# Resources

Resource is a piece of content (string) which can be translated.


# Manage resources

* go to Admin area -> Resources

## Add new resource

* go to Admin area -> Resources
* click New


* form

![Resource form](img/resource-new.png)
 



Resource:
* name - should be only English letters
* description - any text to describe it
* Content - value for the resource in different languages
 

## View usage of the resource
 
You can see views (templates) where the resource is used.

 
 
# Use resource in view

* use resource name
* its value will be automatically translated for the current language


```haml
=::Optimacms::Resource.resource_name

``` 

or using helper
```haml
=msg.resource_name
```


example:


```haml
# app/views/shared/_footer.html.haml

=msg.footer_copyright
```
 
where 'footer_copyright' is name of the resource.
