# What this does:
If the user edited the config file while the plugin is running, you'll have to refresh the config to get the new data

# How?:
call the reloadConfig(fileName) & saveConfig(fileName)
example:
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
MainClass.getMainClass().reloadConfig("config.yml");
MainClass.getMainClass().saveConfig("config.yml");
```