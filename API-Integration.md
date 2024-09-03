HTGLoggers provides an API that other plugins can use to log custom events. This section explains how to integrate HTGLoggers with your plugin.

## Getting Started
To use the HTGLoggers API, include it as a dependency in your plugin's plugin.yml:
```yaml
depend: [HTGLoggers]
```

## Example Usage
To log a custom event, you can call the LogEvent from your plugin:
```yaml
import org.bukkit.Bukkit;
import pl.htgmc.htgloggers.events.LogEvent;

// Example code to log a custom message
Bukkit.getServer().getPluginManager().callEvent(new LogEvent("Custom event message"));
```

For more advanced integration, see the [Events and Listeners](https://github.com/WaleonGames/htgloggers/wiki/Events-and-Listeners) page.
```yaml

### 5. Events and Listeners

**Title**: Events and Listeners

**Content**:

```