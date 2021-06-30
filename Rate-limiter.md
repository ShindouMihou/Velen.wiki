## ⌛ Velen Rate Limiter
The cooldown handler for Velen, this is an extremely simple implementation and doesn't have much settings other than
being able to change the duration of the cooldown, the message of the cooldown (which is done when building Velen). You
can change the cooldown of Velen and the message by modifying them during build, for example:
```java
Velen velen = Velen.builder()
                .setDefaultCooldownTime(Duration.ofSeconds(10))
                .setRatelimitedMessage((remainingSeconds, user, channel, command) -> 
                    "You are currently rate-limited for " + remainingSeconds + " seconds.");
```