HTGLoggers provides custom events that other plugins can listen to and react to.

## Available Events
* LogEvent: Used to log custom messages to the HTGLoggers system.
* LogRequestEvent: Requests HTGLoggers to create a new log file for a specific plugin.

## Example Listener
Below is an example of how to create a listener for LogEvent:
```java
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import pl.htgmc.htgloggers.events.LogEvent;

public class ExampleListener implements Listener {

    @EventHandler
    public void onLogEvent(LogEvent event) {
        // Handle the log event
        System.out.println("Log message received: " + event.getMessage());
    }
}

```
```yaml

### 6. Logging Formats

**Title**: Logging Formats

**Content**:

```