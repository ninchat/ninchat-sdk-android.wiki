Ninchat support session resuming. In order to resume a session using existing saved credentials from our application; we need to create and pass ( optional ) NinchatSessionCredentials object instance. 

Here is an example of storing existing session details using shared-preference

* Our shared preference where we stored session-related information.

    ```kotlin
    val pref = applicationContext.getSharedPreferences("pref", MODE_PRIVATE)
    ```

* Creating a session credential object instance using existing session details

    ```kotlin
    var sessionCredentials: NinchatSessionCredentials? = null
    if (pref.getString("user_id", null) != null) {
        sessionCredentials = NinchatSessionCredentials(
            pref.getString("user_id", null),
            pref.getString("user_auth", null),
            pref.getString("session_id", null))
    }
    ```

* Pass session credentials in the builder instance
    ```kotlin
    builder.setSessionCredentials(sessionCredentials)
    ```

_One way to get and update user credentials is to listen `onSessionInitiated`, `onSessionInitFailed` callback(s) from `NinchatSDKEventListener`. When a session is initialized we can catch the user id, user auth, and session id related information which we can later pass by call `setSessionCredentials` method._

```kotlin
private val eventListener: NinchatSDKEventListener = object : NinchatSDKEventListener() {
    override fun onSessionInitiated(sessionCredentials: NinchatSessionCredentials) {
        Log.e(">>", sessionCredentials.toString())
        Handler(Looper.getMainLooper()).post {
            val pref = applicationContext.getSharedPreferences("pref", MODE_PRIVATE)
            val editor = pref.edit()
            editor.putString("user_id", sessionCredentials.userId)
            editor.putString("user_auth", sessionCredentials.userAuth)
            editor.putString("session_id", sessionCredentials.sessionId)
            editor.apply()
        }
    }

    override fun onSessionInitFailed() {
        Log.e(">>", "session failed")
        Handler(Looper.getMainLooper()).post {
            val pref = applicationContext.getSharedPreferences("pref", MODE_PRIVATE)
            val editor = pref.edit()
            editor.remove("user_id")
            editor.remove("user_auth")
            editor.remove("session_id")
            editor.apply()
        }
    }

    override fun onSessionError(error: Exception) {
        Log.e(">>", error.localizedMessage)
    }

    override fun onEvent(params: Props, payload: Payload) {
        Log.e("On Event >>", params.toString())
        if(params.getString("event") != "error" ) {
            return
        }
        // there is an error event. may be process error event based on application needs
        when(params.getString("error_type")){
                "permission_already_spent", "permission_expired" -> {
                // close ninchat session and try with valid secure metadata
                ninchatSession?.close()
            }
        }
    }
}
```