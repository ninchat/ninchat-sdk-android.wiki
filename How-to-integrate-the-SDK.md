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
The SDK can be started by calling the start method. The method takes the calling activity as a parameter:
```kotlin
ninchatSession.start(this)
```

The `start` method opens the SDK UI automatically.

The SDK does some things asynchronously before the SDK UI opens. Therefore it is recommended that the host application displays a spinner or some other visual cue after the SDK has been started. The spinner/whatever can be dismissed when

1. The SDK returns and the `onActivityResult` method of the calling Activity is called with the default or the given `requestCode` (see the [Optional parameters](#optionalparameters) section) or
2. The host application sets a `NinchatSDKEventListener` to the `NinchatSession` object when creating it (see the [Low-level API access](#lowlevelapi) section) and listens to the `onSessionStarted` event that gets called when the SDK will open its UI.

If there be any issues with the SDK init, the `NinchatSDKEventListener`'s `onSessionInitFailed` method will be called. The `NinchatSDKEventListener` class has also a method `onSessionInitiated` that gets called when the SDK has successfully fetched the configuration.

As of 0.5.0 `onSessionInitiated` will return a `NinchatSessionCredentials` object which client should store in case the app crashes/process is killed. When passing this object to `NinchatSession` constructor the previous session will be opened. If `null` is passed a new session will be opened. If the session is not valid `onSessionInitFailed` will be called and the saved object should be cleared. Saved object should also be cleared every time `onActivityResult` is invoked.


By default, the request code parameter is NinchatSession NINCHAT_SESSION_REQUEST_CODE. The calling activity can observe the result of the SDK opening by checking the result code in its onActivityResult method for the selected request code. If the SDK has joined a queue, the result code will be Activity.RESULT_OK while in the other cases it will be Activity.RESULT_CANCELLED.

Alternatively, if the client knows the queue ID it wants to join, the SDK can be started by calling the start method with the queue ID (String):


- ### <a name="optionalparameters"></a>Optional parameters
    Ninchat session can optionally be started with

    - <a name="with_metadata"></a> [Start session with metadata](https://github.com/somia/ninchat-sdk-android/wiki/Start-session-with-metadata)
    
    - <a name="with_queue"></a>Start a session with given queue. These methods open the SDK directly to the queueing view for that given queue.
        ```kotlin
        session.start(activity, queueId);
        session.start(activity, requestCode, queueId);

- ### <a name="lowlevelapi"></a>Low-level API access
   The SDK exposes the low-level communication interface with the method `getSession()` in the `NinchatSession` class. The host app may use this object to communicate to the server, bypassing the SDK logic. [:book: More Details](https://github.com/somia/ninchat-sdk-android/wiki/Low-level-API-access)

<p align='right'>
  <a align="right" width=100 height=100 href="https://github.com/somia/ninchat-sdk-android/wiki/Overriding-SDK-assets"> Next </a>
</p>