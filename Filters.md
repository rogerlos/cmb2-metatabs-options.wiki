CMO has two filters available for you to add HTML markup before or after the options page form. Either expects the string sent to the filter to be HTML, but this is not actually checked at this time.

By default, there is no text before or after the form, so you do not need to work with any passed values.

The filters are

* cmb2metatabs_before_form
* cmb2metatabs_after_form

Use them like so:

```php
add_filter( 'cmb2metatabs_before_form', 'my_before_form' );

function my_before_form() {
    return '<p>Some stuff before the form!</p>';
}
```