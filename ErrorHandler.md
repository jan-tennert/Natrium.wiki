With the ErrorHandler you can make the command handler do things when an exception is thrown, the bot doesn't have a permission and the user doesn't have a permission.

Builder way:

```kotlin
commandHandler.errorHandler = ErrorHandler { 
        
    onMissingUserPermission { user, permission, commandOrigin -> 
        commandOrigin.sendMessage("You don't have the permission $permission!").queue()
    }

    onMissingBotPermission { user, permission, commandOrigin ->
        commandOrigin.sendMessage("The bot doesn't have the permission $permission!").queue()
    }

    onError { exception, user, commandOrigin -> 
        commandOrigin.sendMessage("Error: ${exception.localizedMessage}").queue()
    }
        
}
```

Through an instance:
```kotlin
commandHandler.errorHandler = object : ErrorHandler() {
    override fun onMissingBotPermission(user: User, permission: Permission, origin: CommandOrigin) {
        origin.sendMessage("The bot doesn't have the permission $permission!").queue()
    }

    override fun onMissingUserPermission(user: User, permission: Permission, origin: CommandOrigin) {
        origin.sendMessage("You don't have the permission $permission!").queue()
    }

    override fun onError(exception: Exception, user: User, origin: CommandOrigin) {
        origin.sendMessage("Error: ${exception.localizedMessage}").queue()
    }
}
```