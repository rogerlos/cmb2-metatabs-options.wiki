CMO has two filters available for you to add HTML markup before or after the options page form (ie, above or below  your metaboxes and tabs). CMO expects either filter to return HTML ready for insertion into the options page.

By default, there is no pre-existing text affected by these filters; your filter can simply return HTML.

The filters are

* `cmb2metatabs_before_form`
* `cmb2metatabs_after_form`

Use them like so:

```php
add_filter( 'cmb2metatabs_before_form', 'my_before_form' );

function my_before_form() {
    return '<p>Lorem ipsum dolor...</p>';
}
```