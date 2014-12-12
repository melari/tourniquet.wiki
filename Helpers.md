By default there are two helper classes included with tourniquet in the /helpers directory. To add more, simply add the file paths to the `tourniquet_loader.php` file.

### Debug

`Debug::flush_to_console()` - Writes the debug buffer to the output stream. Without calling this you will not see any debug messages in the browser console.

`Debug::log($message, $color = "black")` - Sends a standard message to the debug buffer in the specified color. The message will be formatted automatically if it is not already a string (ie an array or model).

`Debug::warn($message)` - Sends a warning message to the debug buffer.

`Debug::error($message)` - Sends an error message to the debug buffer.

### String Helper

`StringHelper::contains($haystack, $needle)` - Returns a boolean corresponding to if the haystack contains the needle string.

`StringHelper::starts_with($hackstack, $needle)` - Returns a boolean corresponding to if the haystack starts with the needle string.

`StringHelper::ends_with($hackstack, $needle)` - Returns a boolean corresponding to if the haystack ends with the needle string.

`StringHelper::camel_to_underscore($str)` - Converts the given CamelCase string to an underscore string.

`StringHelper::underscore_to_camel($str)` - Converts the given underscore string to a CamelCase string.

`StringHelper::underscore_to_human($str)` - Converts the given underscore string to a human readable string (eg `"hello_world"` becomes `"Hello World"`)

`StringHelper::lambda_join($delim, $collection, $lambda)` - This will call the given lambda function once for each element in the given $collection. The return results from each of these calls will then be joined together as a string delimited by $delim. For example, this can be useful for creating a string from a list of models:

    $tags = $post->get_map("tags");
    $tag_list = StringHelper::lambda_join(", ", $tags, function($tag) { return $tag->get("name"); });

`StringHelper::lambda_join_with_context($delim, $collection, $context, $lambda)` - Acts the same as `lambda_join` above, except allows you to pass in an extra `$context` variable to the lambda method. The new lambda signature should be: `function($element, $context) { ... }`.

`StringHelper::json_pretty_print($json, $use_html_breaks = false)` - Adds human readable formatting to the provided json string. If `$use_html_breaks` is left as false, newlines and tabs are used. If it is changed to true, then html linebreaks and spaces are used instead.