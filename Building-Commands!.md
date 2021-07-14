## 📛 Velen Command
This is the most amusing part of Velen which takes a lot of inspiration from the library it uses. A VelenCommand is
composed of two parts, the metadata and the event handler which is invoked whenever the command is triggered. A simple
example of a Velen Command is:
```java
VelenCommand.of(
    // The name of the command.
    "hi",

    // The velen instance.
    velen,

    // The event handler which will be invoked if the command is triggered.
    (event, message, user, arg) -> event.getChannel().sendMessage("Hello!"))

  // Attach directly to the Velen instance.
  .attach();

// Short form
VelenCommand.of("hi", velen, (event, message, user, arg) -> event.getChannel().sendMessage("Hello!")).attach();
```

The example above will trigger if a user says `v.hi` *or whatever the prefix you are using* and will reply with: `Hello!`
while also using the default cooldown. If you want to change the cooldown, simply add `setCooldown(Duration.ofSeconds(someNumber))`
for example (2 second cooldown):
```java
VelenCommand.of("hi", velen, (event, message, user, arg) -> event.getChannel().sendMessage("Hello!"))
                .setCooldown(Duration.ofSeconds(2)).attach();
```

If you want to disable cooldown for the command, simply set the duration to zero like below:
```java
VelenCommand.of("hi", velen, (event, message, user, arg) -> event.getChannel().sendMessage("Hello!"))
                .setCooldown(Duration.ofSeconds(0)).attach();
```

Locking a certain command to a certain server:
```java
VelenCommand.of("hi", velen, (event, message, user, arg) -> event.getChannel().sendMessage("Hello!"))
                .setServerOnly(true, 807084089013174272L).attach();
```

Locking a certain command to a certain role:
```java
VelenCommand.of("hello", velen, (event, message, user, arg) -> event.getChannel().sendMessage("Hi!"))
                .requireRole(852650686872813569L)
                .attach();
```

Locking a certain command to certain permissions:
```java
VelenCommand.of("hello", velen, (event, message, user, arg) -> event.getChannel().sendMessage("Hi!"))
                .requirePermission(PermissionType.MANAGE_CHANNELS)
                .attach();
```

Locking a certain command to only a certain user:
```java
VelenCommand.of("hello", velen, (event, message, user, arg) -> event.getChannel().sendMessage("Hi!"))
                .requireUser(584322030934032393L)
                .attach();
```

Adding a shortcut (alias) to a command:
```java
VelenCommand.of("hello", velen, (event, message, user, arg) -> event.getChannel().sendMessage("Hello " + user.getName()))
                .addShortcuts("hi", "konnichiwa")
                .attach();
```

Setting a description and usage of the command:
```java
VelenCommand.of("hello", velen, (event, message, user, arg) -> event.getChannel().sendMessage("Hi!"))
                .setDescription("Say Hello to Velen!")
                .setUsage("hello")
                .attach();
```

After setting the description, in case you need to use it for a help command, you can easily get the command
through the following (this applies to any parameter of a Velen Command):
```java
velen.getCommand("hello").ifPresent(command -> System.out.println(command.getDescription));
```

Additionally, you can set a category which you can retrieve in bulk which is especially handy for help commands:
```java
VelenCommand.of("hello", velen, (event, message, user, arg) -> event.getChannel().sendMessage("Hi!"))
                .setDescription("Say Hello to Velen!")
                .setUsage("hello")
                .setCategory("Miscelleanous")
                .attach();
```

To retrieve in bulk when building a help command, you can do:
```java
velen.getCategory("Miscelleanous");
```
The example above will return a `List<VelenCommand>` which you can then use to grab the name of the command,
description, usage and the category itself.

You can also move the handler to its own class, as seen on the example below:

### ExampleEvent.class
The event handler class, it's exactly similar to Javacord.
```java
class ExampleEvent implements VelenEvent {

        @Override
        public void onEvent(MessageCreateEvent event, Message message, User user, String[] args) {
            event.getMessage().reply("This is inside a class!");
        }

}
```

### Main.class
The main class where you register all your Velen commands.
```java
// This is pretty much the same as the examples above but with the handler on a different class.
VelenCommand.of("hi", velen, new ExampleEvent()).attach();
```
