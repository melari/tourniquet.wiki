### Layouts

Layouts have all the same functionality of views that will be described below, however you can also call `$this->show_view()` to yield rendering to the actual view.


### Partials

Any view can also be included into another simply by using the built in `include` method. Ie `include Router::path_for("views/example.html.php)`.


### Accessing Controller variables

Because the view is actually rendered from the scope of the controller, you have access to any instance and class level variables of the controller. This means you could set `$this->user` in the controller action, then embed `<?php echo($this->user->get("name")); ?>` into your view HTML to output the name attribute of the user.


### View Generation Helper Methods

There are also several view generation helper methods available for use in views:

`$this->content_for_header()` Outputs some basic html that is suggested to include in the header of most views. Specifically, this will include the tourniquet.js library and flush and `Debug::log` etc. that have been called during the controller execution.

`$this->image(src, hover_src, options)` Generates an img tag with the given `src`. If `hover_src` is not null the tag will include events to change the image to that url during mouse hover. `options` can be passed in to include any other additional parameters in the tag.

`$this->form_for(model, "action", "optional-method")` Generates a form tag with the specified action and method attributes. The default method if none is specified is "POST". Inside of this form, if any of the other form generators are used, they will be filled with data from the specified model object.

`$this->form_for_params("action", "optional-method")` Acts the same as `form_for` except it pulls its values from the url params instead.

`$this->end_form()` Ends a form_for() call and generates a closing form tag.

`$this->text_input("attribute", options_array)` Generates a text input for the given model attribute.

`$this->password_input("attribute", options_array)` Generates a password input for the given model attribute.

`$this->hidden_input("attribute", options_array)` Generates a hidden input for the given model attribute.

`$this->date_input("attribute", options_array)` Generates a date input for the given model attribute.

`$this->text_area("attribute", options_array)` Generates a text area for the given model attribute.

`$this->check_box("attribute", options_array)` Generates a check box for the given model attribute.

`$this->radio_button("attribute", "value", options_array)` Generates a radio button with the specified value for the given model attribute.

`$this->select_box("attribute", options_array, options_array)` Generates a select box with the given options. The options array should be in the format: `array("value 1" => "option 1", "value 2" => "option 2")`.

All the above functions can also take an optional `options_array`. This array can be used to specify a series of key/value pairs that will be included with the generated HTML elements.
If the specified attribute has no value and the `default` option is set, it will be set as the value of the element.

### Tourniquet.js

There are a few client-side JS helpers available in tourniquet.js. Tourniquet takes full use of jQuery and will include it on all pages by default.

`redirect(url, params)` Redirects the user to the specified url with the given params (optional).

`post_redirect(url, params)` Redirects the user to the specified url with the given params as a POST request. This is identical to submitting a form.

`remote_call(url, params, callback, error_callback)` Sends a GET ajax request to the specified url with the given params. After the request is completed, the function specified by callback will be triggered with the completed response text passed in a single parameter. If a HTTP error is encountered while making the call, error_callback will be triggered instead with the error code and message.

`remote_post_call(url, params, callback, error_callback)` Works exactly the same as `remote_call()`, except it sends a POST request.

`remote_file_upload(url, file, params, callback, progress_handler, error_callback)` Similar to `remote_post_call`, except this will upload a file to the server as well. In addition, a progress_handler can be specified.

`generate_query_string(params, ignore_question)` Mainly just as a helper for `remote_call`, this function will generate a url query string (ie "?key1=val1&key2=val2") properly escaped and ready to be used in a url. If `ignore_question` is included, the `?` will be left off of the generated string.

`debounce(id, callback, length = 500)` Debounces some sort of input. For example if you bind an input HTML element onkeydown action to `debounce("my_id", callback)`, the callback function will only be called when the user takes a break from typing (for 500ms by default). This is useful to avoid spamming an AJAX call for instance.

`select(string)` Finds the HTML element(s) matching the given string. This is an alias for jquery's `$()`

`id(id)` Finds the HTML element with the given `id`. This is an alias for jquery's `$("#id")`

`value_of(id)` Another short cut function for `$("#id").value()`.

`set_value(id, value)` Sets the value of the given element to value.

`set_html(id, value)` Another short cut function for `$("#id").html(value)`.

`append_html(id, value)` Appends the given HTML value to the end of the content already in the id.

`toggle(id)` Toggles the display property on the given element between `none` and `block`.