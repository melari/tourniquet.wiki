### Selecting a layout

The layout to be used for this controller can be set using `protected $layout = 'example_layout';` This will search for a layout in the directory `/views/layouts/example_layout.html.php`


### Before/After Filters

Before every action the `public function before_filter($action)` method is called, and after every action the `public function after_filter($action)` method is called. In both cases the `$action` argument contains a string with the name of the action that is/was called. This can be used to create conditional filters if needed.

Note that if you do implement the `before_filter` method, you should _always_ include `parent::before_filter($action);` as the first line of your implementation. This will ensure that your database connection is properly opened.

A few helper functions exist to make writing your filters easier:
```
if ($this->run_for($action, array("show", "edit")))
  $this->load_from_id();

if ($this->run_for_all_except($action, array("index"))
  $this->validate_login_session();
```


### Respond_to Filters

It is possible to limit the file types that actions will respond to. If this is not included in the controller class, then all actions will respond to all filetypes by default.

```
protected static $respond_to = array(
  "html" => array("index", "show", "edit"),
  "json" => array("save", "create", "destroy")
);
```

Note that if you decide to use the `$respond_to` variable, then *all* your actions must be included to ever get called.

### Responders

There are several ways to respond to controller action calls:

200: `$this->render("../views/my_view.php")` - Renders the specified HTML view

200: `$this->respond_with_json(json_object, pretty_print = false)` - Renders the json object to a string. Setting pretty_print to true will include human readable formatting.

302: `$this->redirect("/path/to/redirect")`  - Redirects the user to the given path.

etc: `$this->respond_with_error("404")`      - Redirects the user to the page corresponding to the given error.

### Request Class

The `Request` class offers several important pieces of information for use in your controllers:

`Request::$method` - The method of call (ie "get", "post, etc)

`Request::$type`   - The type of file requested (ie "html", "json", etc). This corresponds to the filetype in the request url.

`Request::$params` - An array of all GET, POST, and in-line (ie set from the router) parameters. If there are overlapping keys specified in different inputs, they will take the precedence: "in-line > POST > GET".


### Sessions and Cookies

There are several helper methods available to your controllers to deal with sessions and cookies:

`Session::get("key")`

`Session::set("key", "value")`

`Cookies::get("key")`

`Cookies::set("key", "value", expire=86400, page="/", domain="")` Note the offset here is in number of seconds from the current time. The default if none is specified is 24 hours.


### Message Flashes

Flashes are a method of sending short transient messages to the next page that loads. These can be set by using `Flash::set("type", "message")` or `Flash::set_now("type", "message")` (overrides the type/flash for this current page.

The flash type and message can then be accessed on the next loaded page by using `Flash::type()` and `Flash::message()`.

Note: There is also a `Flash::clear()` function for resetting the flash values to empty strings. You do not normally need to call this, as they are automatically cleared on each page load.