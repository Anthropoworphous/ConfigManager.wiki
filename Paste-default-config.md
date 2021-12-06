# What this does:
You have to create the config file if there isn't one already so the user can edit it

# How?
ez, example:
```java
//In your main class that extents MultiConfigJavaPlugin
//rename MainClass to your actual class
private static MainClass mainClass;
public static MainClass getMainClass() { return mainClass; }

@Override
public void onEnable() {
    mainClass = this;
}

//anywhere else
//rename "config.yml" to the fileName you want
getConfig("config.yml").options().copyDefaults(true); //I have no clue where options effect the saving operation but it does somehow
MainClass.getMainClass().saveDefaultConfig("config.yml")
//don't worry about overriding the user edited file, saveDefaultConfig will only work if the file doesn't exist
//just call it with reload and call reload on start
```

for more info about reload check [reloading config](https://github.com/Anthropoworphous/ConfigManager/wiki/Reloading-config#how)