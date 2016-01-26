Before reporting a bug in issues, see if any of the following help:

### My Page Does Not Show Up

* Did you specify a legitimate WP admin page in `$args['topmenu']`?
* Did you accidentally send `null` to `$args['topmenu']`?
* Did you configure your own menu arguments, and remember to also set `key`, `title`, `topmenu` and `postslug` with the appropriate values?
* Did you configure your own menu arguments, and are you sure they're correct for the appropriate WP menu page function?

### My Metabox Does Not Show Up

* Did you set the `show_on` property correctly and call the `object_type` method on the box?
* Does the box have a unique id?
* If using tabs, did you be sure to assign the box to a single tab (or put it in the sidebar if using a 2-column layout)?
* If using a single column layout, is the box assigned to the `side` context?

### My Options Values Are Missing

* Did you call the `object_type` method on the box?