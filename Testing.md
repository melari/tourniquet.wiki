To run tests, you must first set two routes to match the `run_all` and `run_test_case` endpoints defined in the `TestController`. Once those are set, you can visit the route you chose for the `run_all` action. By default this will run all tests in the `unit` and `functional` directories. Additional test types can be added by editing the `$types` array here: https://github.com/melari/tourniquet/blob/master/controllers/test_controller.php#L16. During all tests the `Config::$env` variable will be set to "test". All functions in each test case will be run automatically (aside from the setup/teardown functions).

It is highly recommended to modify the `TestController` to implement some sort of user validation so that your CI is publicly accessible. 


### Fixtures

Each test case can contain both a `public function setup()` method and a `public function teardown()` method. Generally the setup method is used to instantiate and/or save fixtures. There are a few methods for doing so:

`$this->fixture("ModelName", "FixtureName")` This method will load the specified fixture for the specified model from the json file.

`$this->load_fixtures_to_database("ModelName")` This method will load all fixtures for the specified model and save them to the database. **Note: Be careful that you have set up a different database in `config/database.php` when running with `Config::$env == "test"`!**


### Assertions

There are serveral basic assertions available for use in test cases:

`$this->assert(value)` Asserts that the given value is True.

`$this->refute(value)` Asserts that the given value is False.

`$this->assert_equal(expectation, reality)` Asserts that your expectation and reality are the same.

`$this->assert_not_equal(expectation, reality)` Asserts that your reality is anything but your expectation.

`$this->assert_null(value)` Asserts that the given value is null.

### Mocks and Expectations

Tourniquet includes Phake to handle mocks and expectations. You can read the documentation for it here: http://phake.readthedocs.org/en/latest/


### Making Controller Calls

When writing functional tests, you will most likely need to start a controller's action. To fake a GET/POST request, you can use the function:

`$this->request("get", "/path/to/send.json", array("params" => "value"))`
This will send a request to the router to get parsed. Note that _all_ params must be passed through the array - this includes both POST _and_ GET params. Ie entering `"/path/to/send.json?id=123"` will _not_ set `Request::$params["id"]` to 123.

After making a request, you can use the `Response` class to check the details of the result. This class includes the following data:

`Response::$status`  - The status of the response (ie 200, 302, 404, etc)
`Response::$type`    - The type of the response (ie "html", "json", etc)
`Response::$content` - The rendered content of the page that would be sent to the user.
`Response::$redirected_to` - The url the user would be redirected to if a 302 was thrown.
