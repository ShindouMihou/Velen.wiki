## ⚙️ Velen Prefix Manager
This component is in charge of providing prefixes to all the servers whether it'd be a per-server prefix or a single 
prefix for all servers, by default, all servers uses the prefix `v.` but that is easily changeable through the builder.
```java
Velen velen = Velen.builder().setDefaultPrefix("v.");
```

If you want to use per-server prefixes, you need to have a database where you store the prefixes per-server, for example,
Redis or MongoDB then Velen will handle the storing of the prefixes locally, an example is:
```java
Velen velen = Velen.builder().setPrefixManager(new VelenPrefixManager("v.", 
                        key -> MongoDB.collection("servers", "prefixes")
                               .find(Filters.eq("server", key)).first()
                                .getString("prefix")));
```

The example above uses MongoDB (with a helper class), the flow of the prefix manager would then become like this:
`Check if prefix already exists on local application memory` -> `if not, fetch through MongoDB`

The loader is also not just limited to external databases, in fact, you can even use a `HashMap<Long, String>` and
store stuff there but database is recommended for persistence.
