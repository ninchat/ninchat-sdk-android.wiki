#### NinchatConfiguration

Using `NinchatConfiguration`, we can assign a custom/dynamic username to the client session.

```kotlin
val ninchatConfiguration = NinchatConfiguration.Builder()
                .setUserName("A dynamic user name")
                .create()
```

