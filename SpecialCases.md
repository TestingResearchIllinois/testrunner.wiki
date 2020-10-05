
This wiki describes some special cases one may want to use testrunner plugin for and how the plugin would perform under such cases.

- Running the same test twice - testrunner can run the same test twice as expected but because the output JSON files uses each test name as a unique identifier for the tests that are run, only the result of the last run of the same test will be saved
- @FixMethodOrder annotations - testrunner will ignore all such annotations
- Interleaving test methods from different classes - if testrunner is asked to run ClassB.test1 then ClassA.test1 then ClassB.test2, the @BeforeClass of ClassB will only be run once (when ClassB.test1 runs). That is, when ClassB.test2 runs it will no longer run ClassB's @BeforeClass even though ClassA's @BeforeClass ran inbetween it and ClassB.test1. Each test will still run its own @Before method as expected. 
