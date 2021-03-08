### Creating the API client

***

In order to use the SDK you need to create an instance of the `NinchatSession` class with the help of `NinchatSession.Builder`. 
`NinchatSession` takes two mandatory parameters

 - application context
 - configuration key

```kotlin
import com.ninchat.sdk.NinchatSession;
...
val builder = NinchatSession.Builder(applicationContext, configurationKey)
val ninchatSession = builder.create()
```

Additional build-time configuration parameter(s) can be passed for more advanced uses.

- [Pass Ninchat configuration](https://github.com/somia/ninchat-sdk-android/wiki/NinchatConfiguration)
    ```kotlin
    builder.setConfiguration(ninchatConfiguration)
    ```
- [Set SDK event listener(s)](https://github.com/somia/ninchat-sdk-android/wiki/NinchatSDKEventListener)
    ```kotlin
    builder.setEventListener(eventListener)
    ```
- [Set SDK log listener(s)](https://github.com/somia/ninchat-sdk-android/wiki/NinchatSDKLogListener)
    ```kotlin
    builder.setLogListener(logListener)
    ```
- [Set existing session credentials to resume a session](https://github.com/somia/ninchat-sdk-android/wiki/Resume-a-session)
    ```kotlin
    builder.setSessionCredentials(sessionCredentials)
    ```
- [Set a list of preferred environments](https://github.com/somia/ninchat-sdk-android/wiki/Set-preferred-Environment)
    ```kotlin
    builder.setPreferredEnvironments(listOf("my_preferred_env").toTypedArray())
    ```

### Starting the API client

***
