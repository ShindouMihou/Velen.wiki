# 🎈 Getting Started with Velen
This part of the wiki aims to get you comfortable with using Velen as fast as possible by guiding you one step at a time over how to use the library. The library's design takes a lot of inspiration from Javacord which means, if you are already using Javacord, then most if not all of the features of Velen will be easy for you to get into.

We highly recommend understanding **Javacord** and **Discord Bot Development** first (along with **Java**) before getting into Velen as this library uses plentiful of `Lambdas` and a little bit of `Optionals` along with `CompletableFutures` which aren't for pure beginners of Java.

## Setting Up Velen
To setup Velen, you first have to create a `Velen` component (Read more at [Velen Component Page](https://github.com/ShindouMihou/Velen/wiki/Velen-Main-Component)) which is the main component of Velen which is in charge of handling and processing everything. The component is extremely configurable with plenty of options to use which we will be going through one by one later, but first, let us create a Velen component through the builder:
```java
Velen velen = Velen.builder().build();
```

Simple, right? Buuuuut! That is not what Velen is for, the purpose of Velen is to simplify the process of making commands in Javacord while also being flexible which is why those configuration options exists. Let us first get into the simplest part which is changing the default cooldown (rate-limiter) of all commands.

## Rate-limiters (a.k.a Cooldowns)
The default rate-limiter or cooldown of all Velen commands can only be configured during the building process of Velen, there are only two settings which you can change and those are the message sent (when the user **first** attempts to execute the command while on cooldown) and the default cooldown time of all the commands (which is used if the command does not have a cooldown specified).

Changing the default cooldown time is simply adding one line to the builder:
```java
Velen velen = Velen.builder()
                   .setDefaultCooldownTime(Duration.ofSeconds(10))
                   .build();
```

By default, the default cooldown time is of ten seconds but you can change it per-command and globally.

## Configuring Messages
The next part of Velen that is configurable is called `Messages` to which the `rate-limit message` is part of, this component of Velen is used to get the message to be sent to the user for certain events like `No Permission` or `No role`.

First of all, we have to understand how the Configurable Message API of Velen works.
### Configurable Message
To understand the Configurable Message API of Velen, there are two things you have to take note. One, all messages follows the same format which means all messages have to go through something like `.ofNormal(...)` or `.ofEmbed`.

Secondly, all configurable messages have two types:
- `Normal`: A message that is sent as text with an expected return type being of `String`.
- `Embed`: A message that is sent as an embed with an expected return type being of `EmbedBuilder`.

The two methods that all configurable messages share are:
- `ofEmbed(...)`: Creates an Embed Message that will be sent when event is triggered.
- `ofNormal(...)`: Creates an ordinary text message that will be sent when event is triggered.

### No Permission Message
An example of configuring the **No Permission** message of Velen is:

#### Normal Message
```java
Velen velen = Velen.builder()
                  .setNoPermissionMessage(VelenPermissionMessage
                        .ofNormal((permission, user, channel, command) -> 
                                          "You do not have the permission(s): " + permission
                                          .stream().map(PermissionType::name).collect(Collectors.joining(", ")) + " to use this command!"))
                  .build();
```

#### Embed Message
```java
Velen velen = Velen.builder()
                  .setNoPermissionMessage(VelenPermissionMessage.ofEmbed((permission, user, channel, command) -> new EmbedBuilder()
                                  .setTitle("You do not meet the permissions!")
                                  .setDescription("You need the permission(s): " + permission
                                  .stream().map(PermissionType::name).collect(Collectors.joining(", ")) + " to use this command!")))
                  .build();
```

And after setting that, if a user attempts to execute a command without the exact permission to use it, the bot will reply (Normal): 
```
You need the permission(s): PERMISSION_A, PERMISSION_B, PERMISSION_C to use this command!
```

### No Role Message
You can also opt to change the `No Role` message as well, an example would be:

#### Normal Message
```java
Velen velen = Velen.builder()
                   .setNoRoleMessage(VelenRoleMessage
                        .ofNormal((roles, user, channel, command) 
                                  -> "You do not have the role(s): " + roles + " to use this command!"))
                   .build();
```

#### Embed Message
```java
Velen velen = Velen.builder()
                   .setNoRoleMessage(VelenRoleMessage
                        .ofEmbed((roles, user, channel, command) 
                                  -> new EmbedBuilder()
                        .setTitle("You do not meet the roles!")
                        .setDescription("You need the role(s): " + roles + " to use this command!")))
                   .build();
```

What Velen would do when the user does not have the role to use the command would send a message like (Normal):
```
You need the role(s): @ROLE_A, @ROLE_B to use this command!
```
Naturally, we have all `ALLOWED_MENTIONS` disabled **which means the bot will not ping the roles mentioned**.

### Rate-limited Message
You can also opt to change the `No Role` message as well, an example would be:

#### Normal Message
```java
Velen velen = Velen.builder()
                  .setRatelimitedMessage(VelenRatelimitMessage
                        .ofNormal((remainingSeconds, user, channel, command) 
                                 -> "Please wait " + remainingSeconds + " seconds to use this command!"))
                  .build();
```

#### Embed Message
```java
Velen velen = Velen.builder()
                  .setRatelimitedMessage(VelenRatelimitMessage
                        .ofEmbed((remainingSeconds, user, channel, command) 
                                 -> new EmbedBuilder()
                                .setTitle("You are rate-limited!")
                                .setDescription("You are currently rate-limited for " + remainingSeconds + " seconds!")))
                  .build();
```

## Prefix Manager
Another easy to understand option of Velen which is the Prefix Manager, this is where you set the default prefix that will be used
on all servers (unless you configure the Prefix Manager to use a per-server prefix which we will get into later), yes you heard me right... per-server prefixes is supported easily through this!

But first, before we move to the per-server prefixes, let us change the default prefix that Velen will use on all servers which is `v.`. Changing this prefix is as simple as adding one single line on the builder:
```java
Velen velen = Velen.builder().setDefaultPrefix("a.").build();
```

The line above will make Velen use the prefix: `a.` on all servers from now on.

BUUUT! You can use per-server prefixes, this requires you to have a database of some sort, for example: `MongoDB` or `Redis`. To setup Velen to use a per-server (persistent) prefix, all you need is to create a new `VelenPrefixManager` and add it to the builder, an example:
```java
Velen velen = Velen.builder().setPrefixManager(new VelenPrefixManager("v.", 
                        key -> MongoDB.collection("servers", "prefixes").find(Filters.eq("server", key)).first()
                               .getString("prefix"))).build();
```

What the line above does is tell Velen to fetch the prefix on the `MongoDB` database and cache it to use for the exact server. The `key` value is the server's id. You can also use a non-persistent version or a hard-coded through the default Velen Prefix Manager, an example would be:
```java
Velen velen = ...;
velen.getPrefixManager().setPrefix(123123123L, "prefixHere");
```

### Changing the Database Value Through VelenPrefixManager
With `v2.0`, you can now set the prefix of the server through `VelenPrefixManager` by first creating a special type of `VelenPrefixManager` which is: `new VelenPrefixManager(Default Prefix, Loader for Server Prefixes, Modifier for Server Prefixes)`, an explanation of all the parameters are:
- `Default Prefix`: This is the default prefix that all servers will use if the `Loader` returns nothing.
- `Loader for Server Prefixes`: This is the loader which Velen will use to get the prefix of the user from the database.
- `Modifier for Server Prefixes`: This is ran whenever the method `setPrefix(Server ID, Prefix)` is used, it should be used to change the database value, for example: `(pair -> database.set(pair.getLeft(), pair.getRight())`. In the example, `pair.getLeft()` is the `Server ID` and `pair.getRight()` is the `New Prefix`.

## Blacklisting (ignoring users)
Velen supports blacklisting users from triggering commands on the bot which you can easily setup by adding a Blacklist on the builder (non-persistent blacklist example):
```java
Velen velen = Velen.builder().setBlacklist(new VelenBlacklist()).build();
```

If you want to blacklist a user, all you have to do is simply:
```java
velen.getBlacklist().add(userId);
```

To remove, all you have to do is:
```java
velen.getBlacklist().remove(userId);
```

The two methods above will only modify the internal blacklist and won't touch your database which means, if you are using
a persistent database, additional means are needed. For example, if you are making changes onto your database through a method 
like add, you have to use either methods as well to apply the changes to internal list.

You can also opt to refreshing it which uses the loader you set when building the blacklist, the method to refresh
the user is simply:
```java
velen.getBlacklist().refresh(userId);
```

**BUT** the method above as I mentioned, requires a loader which you can quickly build when constructing the blacklist, 
for example (MongoDB with a Helper Class):
```java
new VelenBlacklist(aLong -> MongoDB.collection("blacklists", "someBot").find(Filters.eq("userId", aLong)).first() != null);
```

The reason why we are using `!= null` on the above is because the blacklist expects a `boolean` as a return, and so, the database
is expected to be something similar like: `If the user is on the database, then the user is blacklisted otherwise not`.

**We recommend placing `null` or not adding `setBlacklist()` at all if you are not using the blacklist
since a null blacklist is a signal to the application that we are not using a blacklist (to stop the application from heading
to the blacklist and getting the value and instead assume no one is blacklisted).**

## Finalizing Velen
After building your Velen instance, you can finally attach it to Javacord to start listening. All you have to do to make Velen work
after building it is simply `.addListener(velen)` on your DiscordApiBuilder, example:
```java
Velen velen = Velen.builder().setDefaultPrefix("v.").build();
VelenCommand.of("ping", velen, (event, message, user, args) -> message.reply("Pong!")).attach();

DiscordApi api = new DiscordApiBuilder().setToken(token)
                 .addListener(velen).login().join();
```

## Building Commands
Oops, did you perhaps see the way of building commands over there? Indeed, your eyes weren't seeing wrong. To build commands on Velen is super simple, all you have to do is add a single line:
```java
VelenCommand.of("name", velen, (event, message, user, args) -> message.reply("This is where you handle the events")).attach();
```

You can also place them on their own class, more examples and configuration can be found on: [Building Commands!](https://github.com/ShindouMihou/Velen/wiki/Building-Commands!)

## Ending
The guide here are all simple implementations of how to get started with Velen, if you want to learn more about the components, we highly recommend reading the other parts of the [GitHub Wiki](https://github.com/ShindouMihou/Velen/wiki)