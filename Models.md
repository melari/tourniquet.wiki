## Class-level Variables

- `protected static $attributes = array('1', '2')`
    Specifies database attributes of this model.

- `protected static $protected_attributes = array('1')`
    Specifies attributes that cannot be set through mass assignment (ie by passing an array into the constructor). They can still be set by using the `set` function through.

- `protected static $readonly_attributes = array('3')`
    Specifies attributes that are read from the database but never saved. By default this is set to "updated_at" and "created_at" if not overridden.

- `protected static $table = 'table'`
    Specifies the corresponding table name for this model.


## Relation Mapping

    public function mappings()
    {
      $this->map("label", "type", "OtherClassName", $options = array());
    }

- Sets up the relational mappings for this model. The "label" argument is the name by which this map will be accessed using `get_map("label")`.

- The "OtherClassName" argument of the function specifies the name of the model which the relation is to. This should be capitalized as it corresponds to the class name.

**Map Relation Types**

Type can be one of 5 different relation types, one of which must be specified as the "type" argument:

"1!-1" - A one to one relation with the reference column on this model.

"1-1!" - A one to one relation with the reference column on the _other_ model.

"1-N"  - A one to N relation with this model having 1 corresponding model (ie this model has the reference column)

"N-1"  - A one to N relation with this model having N corresponding models (ie the other model has the reference column)

"N-N"  - An N to N relation. These types of relations _must_ have an extra table to join them. The name of this table should be specified in the options hash (see below).


**Map Options Hash**

Finally some additional options can be passed in as a hash in some special cases:
- `table_name`: For "N-N" relations, this sets the name of the relation table.
- `reference_column_name`: This sets the name of the column where the ID of the relation is stored. If this option is excluded it will be automatically inferred by the class names of the models involved.
- `other_reference_column_name`: This sets the name of the secondary column where the ID of the relation is stored. This is _only_ used in "N-N" relations as it is the only relation type where two columns are used.

### Following a mapping:

Maps can be followed by using the `model->get_map("label_name", $conditions = array())` function.

`model->map_contains("label", $other_model)` To just check if a model is included in a relation this function can be used. Currently it only supports N-N relations.

### Adding/Removing from N-N mappings:

To add to an N-N mapping without having to use `Database::query`, you should make use of the following two functions:

`model->add_map("label_name", $map_model)` - This will add a row to the N-N relation table with this model's id and $map_model's id.

`model->remove_map("label_name", $map_model)` - This will search the N-N relation table for a row with this model's id and $map_model's id and remove it if it exists.

`model->remove_all_map("label_name")` - This will remove all rows the N-N relation table with this model's id. This can be handy for in `on_destroy()` callbacks.

## Validations

    public function validations()
    {
      $this->validate_presence_of("attribute_name", "optional-error");
      $this->validate_uniqueness_of("attribute_name", "optional-error");
      $this->validate_uniqueness_of(array("attribute1", "attribute2"), "optional-error");
      $this->validate_format_of("attribute_name", "format_regex", "optional-error");
    }

Validations run before any time the model is saved. If any validation fails, its message will be put into the `$validation_errors` array and the model will _not_ be saved. There are three types of validations currently available:

`validate_presence_of`   - Ensures that the given attribute has a non-empty value.
`validate_uniqueness_of` - Ensures that the given attribute only appears once in the database. You can also pass in an array of attributes to ensure that the given combination of attributes only appears in the database once.
`validate_format_of`     - Ensures that the given attribute matches the regex string.
`validate_value_of(attribute, valid values)`      - Ensures that the value of the given attribute is included in the supplied array of allowed values.

_Note: If no error message is specified for the validation, a default one will be used. However, custom error messages can be useful for displaying to the user._

### Custom Validators

Custom validators can be written by calling `$model->add_validation_error('custom error message', 'default error message')`

## Selectors

There are several ways to create instances of models:

`new MyModel(123)`       - Attempts to load MyModel from the database with an ID of 123.

`model->load_by_id(123)` - Does the same as above.

`new MyModel(array())`   - Creates a new MyModel using mass assignment.

`MyModel::all()`         - Returns an array with all instances of MyModel from the database.

`MyModel::find(params_array, conditions_array)`
    - Searches the database for models that match attributes passed in by the params_array. The conditions array can be used to specify "order_by", "limit", and "offset". In addition, if the conditions array contains an element named "count", the function will just return an integer with the number of records that would be found from the query.

There are also several special params available for use to do special query types (such as LIKE and IN).

`"date (<)" => "1234"` will generate `date < '1234'`.

`"date (>)" => "1234"` will generate `date > '1234'`.

`"content (LIKE)" => "search"` will generate `content LIKE 'search'`. 

`"content (%LIKE%)" => "search"` will generate `content LIKE '%search%'`.

`"content (LIKE%)" => "search"` will generate `content LIKE 'search%'`.

`"id (IN)" => "SELECT post_id FROM tags WHERE name='bob'"` will generate `id IN (SELECT post_id FROM tags WHERE name='bob')`. *Note: The subquery passed in is not sanitized automatically.*

`"id (NOT IN)" => SELECT post_id FROM tags WHERE name='bob'"` will generate `id NOT IN (SELECT post_id FROM tags WHERE name='bob')`. *Note: The subquery passed in is not sanitized automatically.*

`"content (LOWER)" => "search"` will generate `LOWER(content) LIKE 'search'`.

To specify a raw query you can use the condition `use_raw = true`, then give your raw where condition in the `raw` param. For example:
`MyModel::find(array('raw' => 'timestamp >= INTERVAL 5 MINUTES'), array('use_raw' => true));`

`MyModel::find_one(params_array, conditions_array)`
    - Similar to MyModel::find, but will only return the first model found. If none is found, then `null` will be returned.

`MyModel::query(raw_sql_string)`
    - Searches the database for models using the given raw sql string as the where clause. **Warning: You must take sql injection prevention into your own hands here. Make use of `Database::sanitize()`.**

`MyModel::update_all(updates_array, params_array)`
    - Updates all rows of MyModel that match the params_array conditions, applying the changes specified in updates_array. For example `User::update_all(array("authorized" => true), array("admin" => true))` would update all users that are admins to be 'authorized' using a single SQL query.


## Scopes

Sometimes, you want to use a certain selector over and over. In this case, it may be a good idea to define a model scope. Scopes can be added in a similar way to mappings:

    protected static $scopes = null;
    public function scopes()
    {
      $this->scope("valid", array("valid" => true));
    }

This scope can then be run by using:

`MyModel::get_scope("valid", $options)`

## More useful functions

`as_json()`            - Converts this model to a json string (includes all the models database attributes).

`Model::array_to_json($array, optional whitelist, optional blacklist)` - Converts an array of model objects to a json string. Optionally you can include a whitelist and/or a blacklist of attributes that will be permitted into the json string. Default is null for both lists (ie all attributes included).

`matches(array())`     - Checks if the model's attributes match the attributes in the given array.

`Model::filter($model_array, $filter)`   - Runs `matches` on each of the models in the model_array with the given filter. Returns a new list of models which all match the given filter.

`name()`               - Converts this model's class name from CamelCase to lower_under_score.

`id(optional_default)`                 - A shorthand for getting the ID of the model. If the model does not have an ID yet (ie it is not saved), `null` will be returned or (if specified) the given default value.

`get('name')`          - Gets the value of the given attribute.

`set('name', 'value')` - Sets the value of the given attribute.

`save()`               - Runs the validations and saves the model to the database if they are successful.

`destroy()`            - Deletes the database record for this model. This will trigger the `on_destroy()` callback.

`Model::destroy_all(params = array(), use_callbacks = false)` - Destroys all models that match the given params array. If `use_callbacks` is set, then the `on_destroy()` callback will be called for each model. It is faster to keep this as false however.

`table_name()`         - Gets the name of the table used by this model.

`update_from_params(array())` - Updates this model's attributes to the values passed in by the params (uses mass assignment, so be wary of `$protected_attributes`.

`run_validations()`    - Run the validations immediately without calling `save()`.