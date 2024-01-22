Each test project that uses the testing framework can include a `testConfiguration.json` file which is used to configure the framework. This file should exist at the root level of the test project.

If this file does not exist, or if it contains an empty JSON document, the default values will be used for all configurations and the following message will be recorded in the test execution log:

```txt
A test configuration file 'testConfiguration.json' could not be found, or does not contain any settings. Using default test configuration settings.
```

This [summary](Summary-of-Test-Configuration-Options) shows all of the configuration options available.
