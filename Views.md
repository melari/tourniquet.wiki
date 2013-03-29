### Layouts

Layouts have all the same functionality of views that will be described below, however you can also call `$this->show_view()` to yield rendering to the actual view.


### Accessing Controller variables

Because the view is actually rendered from the scope of the controller, you have access to any instance and class level variables of the controller. This means you could set `$this->user` in the controller action, then embed `<?php echo($this->user->get("name")); ?>` into your view HTML to output the name attribute of the user.


### View Generation Helper Methods

There are also several view generation helper methods available for use in views:

`$this->content_for_header()` Outputs some basic html that is suggested to include in the header of most views. Specifically, this will include the tourniquet.js library and flush and `Debug::log` etc. that have been called during the controller execution.

`$this->form_for(model, "action", "optional-method")` Generates a form tag with the specified action and method attributes. The default method if none is specified is "POST". Inside of this form, if any of the other form generators are used, they will be filled with data from the specified model object.

`$this->end_form()` Ends a form_for() call and generates a closing form tag.

`$this->text_input("attribute")` Generates a text input for the given model attribute.

`$this->password_input("attribute")` Generates a password input for the given model attribute.

`$this->hidden_input("attribute")` Generates a hidden input for the given model attribute.

`$this->date_input("attribute")` Generates a date input for the given model attribute.

`$this->text_area("attribute")` Generates a text area for the given model attribute.

`$this->check_box("attribute")` Generates a check box for the given model attribute.

`$this->radio_button("attribute", "value")` Generates a radio button with the specified value for the given model attribute.