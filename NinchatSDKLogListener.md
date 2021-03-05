Using `NinchatSDKLogListener`, we can listen to SDK logs. It is useful when you want to collect SDK-related logs, filter, and store/send them to your own log store.

```kotlin
private val logListener: NinchatSDKLogListener = object : NinchatSDKLogListener {
    override fun onLog(message: String?, throwable: Throwable?) {
        Log.d(">>", "$message ${throwable?.message}")
    }
}
```  