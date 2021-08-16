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

Selection menus are also pretty easy:

```kotlin
channel.sendMessage("Click a button!")
     .setActionRows {
         row {
             selectionMenu(
                 generateId(),
                 placeholder = "Select two options!",
                 range = 1 to 2, //You can select 1-2 options
                 options = { //Add options
                     option("Option1", "op1", description = "This is option 1!")
                     option("Option2", "op2", description = "This is option 2!")
                     option("Option3", "op3", description = "This is option 3!")
                 }
              ) {
                it.reply("You selected ${it.selectedOptions!!.joinToString { it.label }}!").queue()
             }
        }
    }
```