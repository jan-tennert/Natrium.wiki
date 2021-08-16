To enable Natrium on your project, just call `enableNatrium` on your JDABuilder (Otherwise, some things will be broken).

```kotlin
val jda = JDABuilder.createDefault("")
    .enableNatrium()
    .build()
```

Then you can start off using the new cool features, like:

```kotlin
jda.on<MessageReceivedEvent>() {
    if(author.isBot) return@on
    channel.sendMessage("I received a message!").queue()
}
```
