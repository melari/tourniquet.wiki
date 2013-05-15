By default there are two helper classes included with tourniquet in the /helpers directory. To add more, simply add the file paths to the `tourniquet_loader.php` file.

### Debug

`Debug::flush_to_console()` - Writes the debug buffer to the output stream. Without calling this you will not see any debug messages in the browser console.

`Debug::log($message, $color = "black")` - Sends a standard message to the debug buffer in the specified color. The message will be formatted automatically if it is not already a string (ie an array or model).

`Debug::warn($message)` - Sends a warning message to the debug buffer.

`Debug::error($message)` - Sends an error message to the debug buffer.

### String Helper

