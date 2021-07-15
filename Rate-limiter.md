## ⌛ Velen Rate Limiter
The cooldown handler for Velen, this is an extremely simple implementation and doesn't have much settings other than
being able to change the duration of the cooldown, the message of the cooldown (which is done when building Velen). You
can change the cooldown of Velen during build, for example:
```java
Velen velen = Velen.builder()
                .setDefaultCooldownTime(Duration.ofSeconds(10));
```

## Adding Interceptors
You can add your own functions to the Rate-limiter by simply adding different interceptors, an example that would log
a message whenever a user is released from rate-limit is:
```java
velen.getRatelimiter().addInterceptor(ratelimitObject -> log.debug("User {} was released from rate-limit on command {}", ratelimitObject.getUser(), ratelimitObject.getCommand(), 
    RatelimitInterceptorPosition.RELEASE);
```

***
As of `Velen 2.0`, please read [Configureable Message](https://github.com/ShindouMihou/Velen/wiki/Velen-Message-Component) for instructions over how to change the rate-limit message instead.