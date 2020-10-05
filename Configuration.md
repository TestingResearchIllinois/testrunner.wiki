
The following options can be provided in the `configuration` tag of the plugin.
- `className`: This is the fully qualified class name of the class to invoke. The class should implement the `TestPlugin` trait.
- `propertiesPath`: The path to a [properties](https://docs.oracle.com/javase/8/docs/api/java/util/Properties.html) file that will be used throughout the program.

Additionally, the following properties can also be specified in the properties file:

- `testplugin.runner.capture_state` (`boolean`, default `false`)
    - Whether to record heap pollution (using the technique described [here](https://experts.illinois.edu/en/publications/reliable-testing-detecting-state-polluting-tests-to-prevent-test-)) and return it as part of the `TestRunResult`. If turned on, this will slow down testing considerably.
- `testplugin.runner.timeout.universal` (`int`, default `-1`)
    - If a positive value is specified, an automatic timeout will be added to every test for the specified number of seconds.

The following properties are specific to the SmartRunner (more details below):
- `testplugin.runner.smart.timeout.default` (`double`, default `10800`)
    - How many seconds to wait for before timing out when running tests if there isn't enough prior information to guess (default is 6 hours).
- `testplugin.runner.smart.timeout.multiplier` (`double`, defualt `4`)
    - How much longer than expected to wait before timing out (e.g., if it expects the tests to take 10 seconds, it will wait 4 * 10 = 40 seconds).
- `testplugin.runner.smart.timeout.offset` (`double`, default `5`)
    - Minimum number of seconds to wait for any order (i.e., will never timeout before 5 seconds).
- `testplugin.runner.smart.timeout.pertest` (`double`, default `2`)
    - A flat number of seconds to wait per test (e.g., if you have 20 tests, it will add 40 seconds to the timeout time).