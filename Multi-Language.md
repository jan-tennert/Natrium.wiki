Natrium has methods to easy create a bot with multiple translations!
You just have to create a **translations** folder in your ressources folder, then a folder with your project name and there you can add translations. (ending with .properties). You can also add arguments as shown below

Example:

en_US.properties:
```properties
kick.user = User %s was kicked from the server! Reason: %s
```

To setup you have to create a translation manager with the name of the folder you created before:
```kotlin
val translationManager = TranslatorManager("test") //Create translation manager
commandHandler.translationManager = translationManager //Set the translation manager in the command handler
GuildManager.defaultLanguage = translationManager["en_US"] //Set the default language
```

To use them now in messages you just have to use Components:
```kotlin
channel.sendMessage(translatable("kick.user", user.name, reason)) //This will try to get the guild languages, if not available it will use the default language

//or if there is no extension function:
channel.sendMessage(translatable("kick.user", guild, user.name, reason))
```

To change the language from the guild just call
```kotlin
guild.language = translationManager["language"]
```

If you use a database to store the languages call
```kotlin
commandHandler.loadLanguages { 
    put(12491019403L /* guild id */, translationManager["language"]!!)
}
```