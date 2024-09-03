# Configuration

HTGLoggers provides a flexible configuration file (`config.yml`) that allows you to customize logging settings.

## Default Configuration

```yaml
logging:
  enabled: true  # Enable or disable logging
  
  format:
    timestamp_format: "yyyy-MM-dd HH:mm:ss"  # Timestamp format for log entries
    join_format: "[{time}] Player joined: {player}"
    quit_format: "[{time}] Player left: {player}"
    chat_format: "[{time}] Chat - {player}: {message}"
    command_format: "[{time}] Command - {player}: {command}"

  events:
    log_join: true    # Log player joins
    log_quit: true    # Log player quits
    log_chat: true    # Log chat messages
    log_commands: true  # Log player commands
```

## Customizing Log Formats

You can customize the log formats using the format section of config.yml. For example, to change the join message format:
```yaml
join_format: "[{time}] Welcome {player} to the server!"
```

```yaml

### 4. API Integration

**Title**: API Integration

**Content**:

```
