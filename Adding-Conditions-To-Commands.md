## ✨ Conditional Commands
You can now add conditions to your commands which will allow you
more flexibility over the conditions of your commands (instead of the limited `requirePermission` or `requireRoles`).

Adding conditions to a command:
```java
VelenCommand.of("say", velen, (event, message, user, args) -> message.reply("Hello World!"))
                .addCondition(event -> event.getMessageContent().contains("Hello"))
                .attach();
```

Adding conditions and condition not met message to a command:
```java
VelenCommand.of("say", velen, (event, message, user, args) -> message.reply("Hello World!"))
                .addCondition(event -> event.getMessageContent().contains("Hello"))
                .setConditionalMessage(VelenConditionalMessage.ofNormal((user, channel, command) 
                                -> "You do not meet the conditions to use this command!"))
                .attach();
```

You can also set the conditional message to an Embed through the Customizable Message API, example:
```java
VelenCommand.of("say", velen, (event, message, user, args) -> message.reply("Hello World!"))
                .addCondition(event -> event.getMessageContent().contains("Hello"))
                .setConditionalMessage(VelenConditionalMessage.ofEmbed((user, channel, command) 
                                -> new EmbedBuilder().setTitle("Conditions not Met")
                                   .setDescription("You do not meet the conditions to use this command!")))
                .attach();
```