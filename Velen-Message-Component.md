## 🗨️ Velen Message Component
This is the part of Velen where you can customize the no permission, no role and rate-limited message as seen on the example
below. To modify the `no permission` message, you can simply create an `VelenPermissionMessage` which would give you the following
parameters: `(List<PermissionType> permission, User user, TextChannel channel, String command)` which you can easily turn into a 
message like this:
```java
Velen.builder().setNoPermissionMessage((permission, user, channel, command) -> "You need the permission(s): " + permission.stream()
                     .map(Enum::name).collect(Collectors.joining(",")) + " to use this command!");
```

An `VelenRoleMessage` which is used for no role messages gives you the parameters `(String roles, User user, TextChannel channel, String command)`
which is nearly identical to the `VelenPermissionMessage` with the exception of the roles being in String format (pre-formatted to mention the roles,
they won't ping or mention the users who have the role since they are sent with a MessageBuilder with no mentions allowed), the default message is:
```java
Velen.builder().setNoRoleMessage((roles, user, channel, command) -> "You need the role(s): " + roles + " to use this command!");
```

The `VelenMessage` which was the original first VelenMessage, is used for ratelimit messages which are sent once every ratelimit cycle which means
the bot will only send this message once for each time the user gets ratelimited. The default message is:
```java
Velen.builder().setRatelimitedMessage((remainingSeconds, user, channel, command) -> "You can use this command in **"+remainingSeconds+" seconds**, " +
                                                  "during this period, the bot will not respond to to any invocation of the command: **"+command+"** for the user. " +
                                                  "This message will delete itself when cooldown is over.");
```