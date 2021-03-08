
The `NinchatSession` class has a setter for audience metadata (i.e. user information).  It's specified as a `com.ninchat.client.Props` object:

- **Plain metadata**
    ```kotlin
    val metadata = Props()
    metadata.setString("Significant Information", 'some string value');
    ...
    ninchatSession.setAudienceMetadata(metadata)
    ```
- We can also set **Pre Audience Auestionnaire answer(s)** in metadata
    ```kotlin
    val answers = Props()
    answers.setBool("some_answer_key", true)
    metadata.setObject("pre_answers", answers)
    ```
- **Ninchat also support setting secure metadata**. To set secure metadata, the key name needs to be as `secure`
    ```kotlin
    metadata.setString("secure", secureMetadata);
    ```
    - [More details on generating secure meta data](https://github.com/ninchat/ninchat-api/blob/v2/master.md#secure-metadata)
    - Notes related to secure metadata 

        If you are using secure metadata in your application, and for some reason, the secure metadata has expired or already in use; Ninchat SDK will throw a relevant error event. *In this case, you have to reinitialize the Ninchat session with a new secure token*. You can leverage the `onEvent` callback to catch the secure metadata-related errors. Along with that, you will receive all Ninchat SDK related low-level events in the `onEvent` callback. 

        - [List of Low-level API events](https://github.com/ninchat/ninchat-api/blob/v2/api.md#events)
        - [List of Low-level API Error types](https://github.com/ninchat/ninchat-api/blob/v2/api.md#error-types)

        For secure metadata-related errors, we are only interested in `permission_already_spent` or `permission_expired`. If any of the errors happens, close the existing Ninchat session, and creates a new Ninchat session with valid secure metadata. Please, check this `onEvent`  sample code implementation for reference.


        ```kotlin
        private val eventListener: NinchatSDKEventListener = object : NinchatSDKEventListener() {
                override fun onSessionInitiated(sessionCredentials: NinchatSessionCredentials) {
                    Log.e(">>", sessionCredentials.toString())
                }

                override fun onSessionInitFailed() {
                    Log.e(">>", "session failed")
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