Natrium also gives an easy builder to build JDA. Example:

```kotlin
DefaultJDA("token") {
    activity = Activity.playing("Game")
       
    intents {
        + (GatewayIntent.DIRECT_MESSAGES + GatewayIntent.DIRECT_MESSAGE_TYPING + GatewayIntent.GUILD_BANS) //Enable
        - GatewayIntent.GUILD_PRESENCE
    }
}
```
There are also: LightJDA and JDA