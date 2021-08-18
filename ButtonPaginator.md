A button paginator can be pretty useful when you have something which doesn't fit in one message. This library makes it really easy to create them!

```kotlin
val channel = ...
val paginator = channel.createPaginator {
    
    maxPage = 20
    
    onPageChanged { builder, page -> //this lambda will be run everytime the page has been changed.
        builder.content = "Page: $page" //You can also easily add your own buttons or selection menus (you can also see them in the wiki):
        builder.addActionRow { 
            dangerButton(generateId(), label = "Button") {
                it.reply("Own button clicked").queue()
            }
        }
    }

}
channel.sendMessage(paginator).queue()
```
This will look like that:\
![](https://i.imgur.com/jyLsJth.gif)

If you want to change the paginator buttons completly you can also do that:
```kotlin
channel.createPaginator {
    
    //...
    firstButton = PaginatorButton(label = "1.")
    nextButton = PaginatorButton(label = "Next", emoji = Emoji.fromUnicode("\uD83D\uDC4D"))
    previousButton = PaginatorButton(label = "Previous")
    lastButton = PaginatorButton(label = "20.", style = ButtonStyle.DANGER)

}
```

You can also add buttons in the same row as the main paginator buttons:
```kotlin
channel.createPaginator {
    
    //...
    beforePaginatorButtons {
       dangerButton(generateId(), "Before")
    }

}
```
![](https://i.imgur.com/1u9GS3G.png)
