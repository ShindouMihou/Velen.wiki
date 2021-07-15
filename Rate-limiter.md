## ⌛ Velen Rate Limiter
The cooldown handler for Velen, this is an extremely simple implementation and doesn't have much settings other than
being able to change the duration of the cooldown, the message of the cooldown (which is done when building Velen). You
can change the cooldown of Velen during build, for example:
```java
Velen velen = Velen.builder()
                .setDefaultCooldownTime(Duration.ofSeconds(10));
```


***
As of `Velen 2.0`, please read [Configureable Message](https://github.com/ShindouMihou/Velen/wiki/Velen-Message-Component) for instructions over how to change the rate-limit message instead.