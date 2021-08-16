Buttons are really easy to create in this library. On a MessageBuilder, MessageAction, or KMessageBuilder just call addActionRow or setActionRows:

```kotlin
channel.sendMessage("Click a button!")
.setActionRows { 
    row {//Create a new row
        dangerButton(generateId(), "Danger button!") { //this lambda function will be called if someone clicks on the button
            it.reply("Danger button clicked!").queue()
        }
    }
                    
    row {
        primaryButton(generateId(), "Primary button!", disabled =  true)
    }
}
```