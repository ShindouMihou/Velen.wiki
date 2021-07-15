## ⚙️ Velen Prefix Manager
Another easy to understand option of Velen which is the Prefix Manager, this is where you set the default prefix that will be used
on all servers (unless you configure the Prefix Manager to use a per-server prefix which we will get into later), yes you heard me right... per-server prefixes is supported easily through this!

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

## 🧱 Changing the Database Value Through VelenPrefixManager
With `v2.0`, you can now set the prefix of the server through `VelenPrefixManager` by first creating a special type of `VelenPrefixManager` which is: 
```java
new VelenPrefixManager(Default Prefix, Loader for Server Prefixes, Modifier for Server Prefixes)
````

An explanation of all the parameters are:
- **Default Prefix**: This is the default prefix that all servers will use if the `Loader` returns nothing.
- **Loader for Server Prefixes**: This is the loader which Velen will use to get the prefix of the user from the database.
- **Modifier for Server Prefixes**: This is ran whenever the method `setPrefix(Server ID, Prefix)` is used, it should be used to change the database value, for example: `(pair -> database.set(pair.getLeft(), pair.getRight())`. In the example, `pair.getLeft()` is the `Server ID` and `pair.getRight()` is the `New Prefix`.