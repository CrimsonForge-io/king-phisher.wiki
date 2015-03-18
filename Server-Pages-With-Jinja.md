The King Phisher server provides Jinja functions to create full HTML pages for common purposes. The full documentation for these functions can be found in the [king_phisher.server.pages](http://king-phisher.readthedocs.org/en/latest/king_phisher/server/pages.html) documentation. These functions can be used to quickly build a full HTML page by calling a single Jinja function.

## CSRF Page
The CSRF page generator will create an HTML page which will forward the parameters to the target URL. This is useful for simulating a login once a user has submitted their credentials. The page at the target URL must be vulnerable to CSRF type attacks. Once the user has been redirected to the target URL, they will no longer be interacting with the King Phisher server.

A common setup for this type of attack involves a second, user-crafted page with the necessary form fields. The crafted page should post to the CSRF page which will allow King Phisher to record the ```username``` and ```password``` fields before forwarding all of the parameters to the CSRF-vulnerable page.

The following example will forward all of the request parameters to the target URL.
```
{{ make_csrf_page('https://test.king-phisher.local/vulnerable/login', request.parameters) }}
```

### Modifying CSRF Parameters
Additional Jinja directives can be used to modify the request parameters if necessary. For example, if the target login page requires that the username and password be passed in variables that are not logged by King Phisher, they can be set in the parameters using the Jinja do extension. In the following example, the target page requires that the username be passed in the ```login_name``` variable, so the do extension is used to copy the value from ```username``` to ```login_name```. Using this, the King Phisher server will record the submitted username, and then copy the value to the ```login_name``` parameter so the target page will function.
```
{% do
  request.parameters.update({
    'login_name': request.parameters['username']
  })
%}
{{ make_csrf_page('https://test.king-phisher.local/vulnerable/login', request.parameters) }}
```

## Redirect Page
The following example can be used to create a page which will redirect the visitor using a meta refresh tag.
```
{{ make_redirect_page('https://www.google.com/', title='Loading Page...') }}
```