CMO can accept the following arguments within the `$args` array when being called via `new Cmb2_Metatabs_Options( $args )`. Please check these carefully if your option page is misbehaving.

Shown below are the argument keys, their default configuration, and notes on their use.

#### key     
`$args['key'] = (string) 'my_option'`

**Required.** WordPress settings key. (Also used when you want to retrieve the values using `get_option()`.)

---

#### title  
`$args['title'] = (string) 'My Options'`

**Required.** Friendly title of the options page.

---

#### topmenu   
`$args['topmenu'] = (string) ''`

**Optional.** This key determines whether your options page will be a top-level menu, a sub-menu of an existing page, or even hidden from the menu system:  

_Empty_ (`''`) will add your options page as a new top-level menu.  

_Existing WP admin page_ (`'general-options.php'`) will add your options page to that page's menu (in this case, "Settings"). See https://codex.wordpress.org/Plugin_API/Admin_Screen_Reference for a list. Note that this should be "edit.php" if you're adding an options page to a custom post type, see "postslug".  

_null_ (`null`) will add your options page but not make it visible in the menu system. You will need to link to it directly from elsewhere in admin.

---

#### postslug
`$args['postslug'] = (string) ''`

**Optional.** This allows you to specify the slug of a custom post type to add an options page to a custom post type (or 'page' to add an options page to the page menu). As far as I know, `'topmenu'` must be "edit.php" for this to work successfully.

---

#### menuargs
`$args['menuargs'] = array()`

**Optional.** This should be a plain array which matches the arguments, in order, provided to `add_menu_page()` or `add_submenu_page()`. This allows you to adjust the menu text and other parameters, but note that you *must* also include in the CMO arguments the appropriate matching values for the keys above--it does not parse this array. 

CMO rather simple-mindedly looks at the number of array elements when determining whether to call `add_menu_page()` (7) or `add_submenu_page()` (6) if this argument is included. No actual data-checking is done. This is an easy way to get a fatal PHP error if you're not careful. Use only if you have a compelling reason to do so.

---

#### jsuri
`$args['jsuri'] = (string) plugin_dir_url( __FILE__ ) . 'cmb2multiopts.js'`

**Optional.** You only need to configure this if you're using tabs and you've moved the JS file in relation to the php class file. The URL should be suitable for using within `admin_enqueue_scripts()`.

---

#### boxes
`$args['boxes'] = array() \\ Array of CMB2 box objects`

**Optional.** But recommended. See metaboxes.

---

#### tabs
`$args['tabs'] = array() \\ Array of tab config arrays`

**Optional.** But recommended. See tabs.

---

#### cols
`$args['cols'] = (int) 1`

**Optional.** Should be either 1 or 2, indicating whether you want a sidebar layout or not. Non-numbers, or numbers other than these will be set to 1.

---

#### savetxt
`$args['savetxt'] = (string) 'Save'`

**Optional.** If you set this to an empty string, the save button will be removed and your options can only be saved if you add it back with the custom field type `options_save_button` in one of your metaboxes. If you simply modify this value, the save button below the form will display whatever you pass here.