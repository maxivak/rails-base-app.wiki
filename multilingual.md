# Multilingual support

## Overview

Languages
* table cms_languages


Page:
* check "Translated" checkbox for the page
* URL: use special symbol `:lang` in URL
```
:lang - for home page
:lang/about - for about page
product/:id/description-:lang - product description page
```

* Edit metadata for each language
* specify template

Template:
* There are two ways of translating content:
    * translate the whole template so it will be a separate template file for each language;
    * have one template for every language and translate content on a page using blocks and/or resources.


Translated template:
* check "Translated" checkbox
* it will generated files on disk like 'textpages/about.en.html.haml', 'textpages/about.ru.html.haml', etc
* edit content for each language


Resources:
* use translated resources



## Links

* make link 

```
=link_to 'About', site_page_path('about')
```
it will return URL like '/en/about' or '/ru/about' depending on the current language.

## Current language

* access current language from view
```
=@lang
```

## Resources
* see [resources](resources)
