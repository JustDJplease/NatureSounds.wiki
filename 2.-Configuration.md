## Configuration
Whilst making this plugin, I tried to make it as configurable as possible. Most messages are translatable and you can easily add your own sounds.

**After loading this plugin for the first time:**

A few files and folders will appear in the `plugins/NatureSounds` directory.

* `/sounds` Sounds folder. This will contain all your sound-configurations.
* `/web` Behind the scenes folder. This should be left untouched.
* `config.yml` Main configuration file.
* `language.yml` Messages configuration file.

### The config.yml
```# General Configuration file for NatureSounds plugin.
# Changes is this file are only applied on a complete server restart!

# The amount of seconds between so called 'sound checks'.
# Default value is 4 (seconds). This means that every 4 seconds, we'll go over all players and check if they should hear any sounds.
# If you LOWER this value: More server impact, and players might hear sounds to frequently.
# If you HIGHER this value: Less server impact, but players might hear less sounds.
interval: 4

# A free port on your hosting machine. This works very similar to services like Dynmap.
# It allows the server to host its own resource pack. The plugin will not work if this port is claimed already.
# Default value is 8080. Typically, you want to use a value between 8000 and 9000.
port: 8080

# Debugging output is disabled by default, as it might lead to unwanted spam in the console.
# There is no need to enable this, unless you're struggling to get the plugin to work and need help.
# If you send me a PM on the Spigot Forums, I will often ask you to enable this.
debug: false
```
**Highlighting a few options:**
* `interval`: Allows you to control how fast this plugin runs & sends sounds to players.
* `port`: A free port on your hosting machine.

The latest version of this file can be found here [config.yml](https://github.com/JustDJplease/NatureSounds/blob/master/src/main/resources/config.yml).)