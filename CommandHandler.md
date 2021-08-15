The Command Handler manages all your commands. To create one just call the createCommandHandler method on a JDA instance:

```kotlin
val jda = ...
val commandHandler = jda.createCommandHandler()
```

From there you can set the global prefix for standard and hybrid commands and add Standard, Hybrid and [SlashCommands](https://github.com/jan-tennert/Natrium/wiki/SlashCommands).