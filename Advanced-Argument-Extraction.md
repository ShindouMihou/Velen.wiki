## 🌟 Advanced Argument Extraction
The advanced argument extraction methods allows you to retrieve arguments in a more advanced matter, for example, have you ever had the problem where you couldn't retrieve the full name of the user that is located at the middle of the arguments (example: `v.command Shindou Mihou`), this is where these methods comes in to help you extract arguments in a more advanced matter.

## 🌮 Extracting Named Arguments
Velen has a method in the utils that allows you to extract named arguments from the user, as seen on the image below:
![Named Arguments](https://media.discordapp.net/attachments/772300902269845504/869198327185563740/unknown.png)

A named argument can be extracted as long as the argument has the format: `--argument=value` and the code to do this is very simple, all you have to do is pass the `String[] args` that you receive during VelenEvent into `VelenUtils.parseArgumentArgsArray(...)` which returns a `Pair<HashMap<String, String>, String[]>` with the HashMap containing all the key-value pair arguments.

An example usage would be:
```java
VelenCommand.of("greet", "Want to be greeted?", velen, (event, message, user, a) -> {
    Map<String, String> arguments = VelenUtils.parseArgumentArgsArray(a).getLeft();
    if(arguments.containsKey("name")) {
       message.reply("Hello " + arguments.get("name"));
    } else {
      message.reply("Hello!");
    }
}).attach();
```

## 🍕 Extracting arguments enclosed in quotes.
Remember the first question above, this is where this method comes in. This allows you to fetch arguments that are enclosed in quotes, allowing you to place spaces as the value of the arguments, as seen on the image example below:

![Spaced Arguments](https://media.discordapp.net/attachments/772300902269845504/869199134446452746/unknown.png)

If, by chance, that quote was needed then you could add an escape key. How it would look would be something similar to this:
```
// Case study 1: We want the user to choose their country name.
"Tokyo, Japan" 3 4 → Tokyo, Japan, 3, 4

// Other case studies.
"1 \" 2 3" 4 → 1 2 " 3, 4
1\ 2 3 4 → 1 2, 3, 4
```

By default, this is already implemented onto VelenEvent as `String[] args` as seen on the example code below:
```java
VelenCommand.of("say", "Tell the bot to say something?", velen, (event, message, user, a) -> {
    if(a.length > 0) {
      message.reply("Hello " + a[0]);
    }
}).attach();
```

## ⭐ Credits
Do you like this feature, then send your appreciation to the author of the PR:
- 🎉 [Joshix-1](https://github.com/Joshix-1)