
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