> ⚠️ **WARNING**
> 
> **Configuration is no longer supported as of version 2.0.0.0**

## Config.yml

Configure logging options for your plugin with the following structure:

### Example Config.yml

```yaml
logging:
  enabled: true  # Enable or disable logging

  format:
    timestamp_format: "yyyy-MM-dd HH:mm:ss"  # Format for timestamps
    join_format: "[{time}] Player joined: {player}"
    quit_format: "[{time}] Player left: {player}"
    chat_format: "[{time}] Chat - {player}: {message}"
    command_format: "[{time}] Command - {player}: {command}"
    teleport_format: "[{time}] Teleport - {player} to {location}"
    advancement_format: "[{time}] Advancement - {player}: {advancement}"
    block_break_format: "[{time}] Block Break - {player}: {block}"

  events:
    log_join: true    # Log player joins
    log_quit: true    # Log player quits
    log_chat: true     # Log chat messages
    log_commands: true # Log commands
    log_teleport: true # Log teleportations
    log_advancement: true  # Log advancements
    log_block_break: true  # Log block breaks
```

## Key Options
enabled: Turn logging on/off.
format: Customize message formats for various events.
events: Control which events are logged.
## Notes
Ensure correct YAML syntax in your config.yml.