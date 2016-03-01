CMO can accept the following arguments within the `$args` array when being called: 

```php
new Cmb2_Metatabs_Options( $args ); 
```
Please check the arguments carefully if your options page is misbehaving. Below are the argument keys, their data type and default value, with notes on their use.

#### key     
`$args['key'] = (string) 'my_option'`

**Required.** WordPress settings key. (Also used when you want to retrieve the values using `get_option( 'my_option' )`.)

---

#### title  
`$args['title'] = (string) 'My Options Page'`

**Required.** Friendly title of the options page.

---

#### topmenu   
`$args['topmenu'] = (string) ''`

**Optional.** This key determines whether your options page will be added via a new top-level menu, as a sub-page of an existing admin page, or even hidden from the menu system:  

_Empty_ (`''`) will add your options page as a new top-level menu.  

_Existing WP admin page_ (for example, `'general-options.php'`) will add your options page to that top-level menu (in this case, "Settings"). See https://codex.wordpress.org/Plugin_API/Admin_Screen_Reference for a list of possible locations to add your page. Note that this should be "edit.php" if you're adding an options page to a custom post type, see "postslug" below.  

_null_ (`null`) will add your options page, but not make it visible in the menu system. You will need to link to it directly from elsewhere in admin.

---

#### postslug
`$args['postslug'] = (string) ''`

**Optional.** This allows you to specify the slug of a custom post type, which will add an options page to its menu (or specify 'page', to add to the WordPress "page" menu). As far as I know, `'topmenu'` must be "edit.php" for this option to work successfully.

---

#### menuargs
`$args['menuargs'] = array()`

**Optional.** This should be a plain array which matches the arguments, in order, normally provided to the WordPress `add_menu_page()` or `add_submenu_page()` functions. This allows you to adjust menu text and other parameters, but note that you *must* also include the CMO required arguments, above, despite the possibility they may be repeated within this argument.

CMO simple-mindedly looks at the number of array elements in this argument when determining whether to call `add_menu_page()` (7) or `add_submenu_page()` (6). CMO does not do much checking of this data, and you may get a fatal PHP error if you're not careful with this argument. (Use only if you have a compelling reason to do so.)

---

#### jsuri
`$args['jsuri'] = (string) plugin_dir_url( __FILE__ ) . 'cmb2multiopts.js'`

**Optional.** You only need to configure this if you're using tabs _and_ you've moved the JS file in relation to the php class file. The string should be suitable for using within `admin_enqueue_scripts()`.

---

#### boxes
`$args['boxes'] = array() \\ Array of CMB2 box objects`

**Optional.** But recommended. See metaboxes in wiki.

---

#### tabs
`$args['tabs'] = array() \\ Array of tab config arrays`

**Optional.** But recommended if you're using tabs. See tabs page in wiki.

---

#### cols
`$args['cols'] = (int) 1`

**Optional.** Should be either 1 or 2, indicating whether you want a sidebar layout or not on your options page. Non-numbers, or numbers other than "1" or "2" will be ignored.

---

#### savetxt
`$args['savetxt'] = (string) 'Save'`

**Optional.** If you set this argument to an empty string, the save button below the form will be removed, and your options can only be saved if you add a save button back with the custom field type `options_save_button` within one of your metaboxes (see the wiki page). If you pass a string to this argument, the save button below the form will display that string instead of the default "Save".