There are currently two configuration files to be set up in Tourniquet, which are in the `config/` directory.

### config/config.php
This file sets up your global application environment variables.
For the most part, the `Config` variables are simply there for your own use in your application. The available values are:

- `Config::$env` (ie 'production', 'staging', etc). This will be set to 'test' when running tests through TourniquetCI.
- `Config::$server` (ie 'main', 'local', 'staging', etc).
- `Config::$mobile` (ie true/false).
- `Config::$app_run_directory` (the subdirectory your app is running in).
- `Config::$redirect_loop_recovery` (if set, tourniquet will redirect to the page specified here if a redirect loop is detected. This can be useful for instructing your users to try deleting their cookies, etc)

_Tip: you are able to check for incoming parameters at this point by using `Request::$params`_

_Tip: you can easily check if the URL of the server contains a string by using `StringHelper::contains($_SERVER['SERVER_NAME'], "my_string")`_

### config/database.php
This file is used to setup your database connection options.

- `Database::$enabled` (defaults to true). Set this to `false` if you will not be using a database with your application.
- `Database::$host` The IP to your mysql database. This is usually `localhost`.
- `Database::$user` The username to use to log in.
- `Database::$password` The password for the given user.
- `Database::$database_name` The name of the database to select on the specified connection.

### config/routes.php
This file is where you set up all your routes for your application. Again, all configuration variables will be loaded at runtime of this file, so you can make use of them if need be. There are a few functions available to be used in this file:

- `self::app_namespace("/dir/to/app")` Specifies the path to your application that should be appended before all urls.
- `self::using_namespace("/namespace")` Specifies a temporary namespace for the following `match` calls. This can be reset to the default by passing in an empty string.
- `self::match("/url/path/:param", "Controller#action")` Matches the given url to a controller action. If you prepend a portion of the path with a `:`, that portion acts as a wildcard, matching any non-empty string. The value entered by the visitor will then be passed into the `Request::$params` array in the form `"param" => "value"`.
- `self::match_error("404", "Controller#action")` Matches the given error type to a controller action.

For example:

    self::using_namespace("/admin");
    self::match("/users/view/:id", "UserController#view");
    self::match_error("404", "ErrorController#not_found");

This would match the url `/admin/users/view/34` and call the `view()` function on the `UserController` class. In addition calling `Request::$params["id"]` from within the controller action would return `34`.
If the url `/admin/users/fakepath` was navigated to, the `not_found()` function on the `ErrorController` class would be called, and the resulting request would have an error header of `HTTP/1.0 404`.

### NOTE: Running from a subdirectory

If you are running your app from a subdirectory, you must set two things:

1) Config::$app_run_directory to the location of your `index.php`. For example if you are running at `mydomain.com/staging/htdocs`, you should set `Config::$app_run_directory = "/staging/htdocs"`

2) The app namespace must be specified in `routes.php` using `self::app_namespace("/staging/htdocs");`

### NOTE: Running without HTTPS

If you really need to run without https, you will likely want to default to insecure cookies. Set `Cookies::$default_secure = false;` in your configuration.