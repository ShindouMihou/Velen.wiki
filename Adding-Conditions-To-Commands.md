## ✨ Conditional Commands
You can now add conditions to your commands which will allow you
more flexibility over the conditions of your commands (instead of the limited `requirePermission` or `requireRoles`).

## 🚳 Adding Conditions to a Command
You can quickly add as many conditions as you want to each command by adding the line `addCondition(event -> ...`, an example of which is:
```java
VelenCommand.of("say", velen, (event, message, user, args) -> message.reply("Hello World!"))
                .addCondition(event -> event.getMessageContent().contains("Hello"))
                .attach();
```

## 🚫 Adding conditions and condition not met message to a command
You can also customize the message that is sent when the condition is not met (by default, it doesn't send a message):
```java
VelenCommand.of("say", velen, (event, message, user, args) -> message.reply("Hello World!"))
                .addCondition(event -> event.getMessageContent().contains("Hello"))
                .setConditionalMessage(VelenConditionalMessage.ofNormal((user, channel, command) 
                                -> "You do not meet the conditions to use this command!"))
                .attach();
```

## 🙅‍♂️ Adding conditions and an embed conditions not met message to a command
You can make the message an Embed instead of an ordinary text message through the help of Customizable Message API, [read more here](https://github.com/ShindouMihou/Velen/wiki/Velen-Message-Component):
```java
VelenCommand.of("say", velen, (event, message, user, args) -> message.reply("Hello World!"))
                .addCondition(event -> event.getMessageContent().contains("Hello"))
                .setConditionalMessage(VelenConditionalMessage.ofEmbed((user, channel, command) 
                                -> new EmbedBuilder().setTitle("Conditions not Met")
                                   .setDescription("You do not meet the conditions to use this command!")))
                .attach();
```