HTGLoggers allows server administrators to customize how logs are formatted in the configuration file.

## Formatting Placeholders
* {time}: The timestamp of the log entry.
* {player}: The player's name involved in the event.
* {message}: The chat message or custom log message.
* {command}: The command that was executed.

## Example Format
```yaml
chat_format: "[{time}] {player}: {message}"
```

This format will produce a log entry like:
```yaml
[2024-09-03 12:34:56] Player1: Hello, world!
```
```yaml

---

### Jak Utworzyć Wiki na GitHubie?

1. Przejdź do repozytorium `HTGLoggers` na GitHubie.
2. Kliknij na zakładkę "Wiki".
3. Kliknij "New Page" i wprowadź nazwę oraz treść każdej strony zgodnie z powyższymi sekcjami.
4. Zapisz każdą stronę klikając "Save Page".

Teraz masz gotową dokumentację Wiki dla swojego pluginu `HTGLoggers`!
```