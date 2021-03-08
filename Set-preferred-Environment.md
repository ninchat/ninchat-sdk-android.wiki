The API client accepts a list of preferred environments as a String array.

With this array, the various parameters used by the SDK are read from the preferred environment data the SDK loads when it is started. When a parameter is missing from the preferred environment data, the SDK tries to read it from the next preferred environment. If the parameter is not found in any preferred environments, the SDK uses the default environment or the parameter key (or a sensible default value) as its value.

    ```kotlin
    builder.setPreferredEnvironments(listOf("fi", "en", "online").toTypedArray())
    ```