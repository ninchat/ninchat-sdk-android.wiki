## NinchatConfiguration

Using `NinchatConfiguration`, we can assign a custom/dynamic username, and other attribuets to the client session.

```kotlin
val ninchatConfiguration = NinchatConfiguration.Builder()
                .setUserName("A dynamic user name")
                .create()

val builder = NinchatSession.Builder(applicationContext, configurationKey)
builder.setConfiguration(ninchatConfiguration)
.....
.....
val ninchatSession = builder.create()
```

### Add one time session bound user name
In order to pass a dynamic session bound custom user name in our SDK, we can call `setUserName` method with a custom name in our `NinchatConfiguration` builder object. It should also support session resuming if same configation object provided from host app.

```kotlin
val builder = NinchatConfiguration.Builder()
builder.setUserName("A dynamic user name")
val ninchatConfiguration = builder.create()
```

### Provide session bound custom chat background
We can override ninchat chat background using our own asset. The chat background must need to be a bitmap drawable image. In order to do that, we can simply pass our bitmap image asset id to `NinchatConfiguration` builder object. It should also support session resuming if same configation object provided from host app.

```kotlin
val builder = NinchatConfiguration.Builder()
builder.setNinchatChatBackground(R.drawable.our_new_background_asset)
val ninchatConfiguration = builder.create()
```


<p align="center">
  <img src="https://imgur.com/AN20G5U" width="350" title="hover text">
</p>