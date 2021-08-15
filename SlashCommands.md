SlashCommands are a new fresh way to make user-safe commands for Discord. This library makes it much easier to work with them in JDA.

You can add Commands pretty easy to the [CommandHandler](https://github.com/jan-tennert/Natrium/wiki/CommandHandler):

```kotlin
commandHandler += command
//If you added all commands, call
commandHandler.finish()
```

Let's create the command variable. There are two ways: The class way or the type safe way:

Type safe way:
```kotlin
val command = slashCommand {

     name = "say" //Slash Command name
     description = "Sends your specified message in the chat" //this is the description of the slash command
     syntax = "say (Message)" //This can be used for a help command
     guildOnlyIds += 800822410030743572 //The command will currently only work on this server

     options { //Add a string option
         string("message", "The message to be sent")
     }

     action { //This will be run when the say command is run
         it.reply("Message: " + it.getOption("message")!!.asString).queue()
     }
}
```

Class way:

```kotlin
object SayCommand : SlashCommand {

    override var name = "say"
    override var syntax = "say (Message)"
    override var description = "Sends your specified message in the chat"
    override val guildOnlyIds = listOf(800822410030743572)
    override val options = buildOptions {
        string("message", "The message to be sent")
    }

    override suspend fun run(event: SlashCommandEvent) {
        event.reply("Message: " + event.getOption("message")!!.asString).queue()
    }

}

val command = SayCommand
```