## API

### HTGLoggers API
The HTGLoggers API provides a straightforward way to manage logging for your Minecraft plugins. You can create log files and save logs both in the console and in dedicated files.

## `pom.xml`

To use the HTGLoggers API in your project, add the following to your `pom.xml` to include it as a dependency via JitPack:

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.WaleonGames</groupId>
        <artifactId>htgloggers</artifactId>
        <version>latest-version</version> <!-- Replace with the latest version -->
        <scope>provided</scope>
    </dependency>
</dependencies>
```
_Ensure you replace latest-version with the actual version of HTGLoggers you want to use._

## `java code`
#### Creating a Log File
To create a log file for your plugin, call the following method:

```java
HTGLoggersAPI.createLogFile("YourPluginName");
```
This will generate a log file named YourPluginName-log.log in the HTGLoggers data folder. Ensure you invoke this during your plugin's initialization.

#### Saving Logs to Files
You can log messages to your plugin's log file with:

```java
HTGLoggersAPI.logToFile("Your log message", "YourPluginName");
```

This appends the specified message to the designated log file.

#### Logging Example
Here’s how to integrate the API into your plugin:
```java
@Override
public void onEnable() {
    Plugin htgLoggersPlugin = getServer().getPluginManager().getPlugin("HTGLoggers");
    if (htgLoggersPlugin instanceof HTGLoggers) {
        if (!htgLoggersPlugin.getDescription().getVersion().equals("now-version")) {
            getLogger().log(Level.WARNING, "HTGLoggers version mismatch! Disabling HTGVoteKick plugin.");
            return;
        }
        HTGLoggersAPI.initialize((HTGLoggers) htgLoggersPlugin);
        getLogger().log(Level.INFO, "HTGLoggersAPI initialized successfully.");
        HTGLoggersAPI.createLogFile("HTGVoteKick");
    } else {
        getLogger().log(Level.WARNING, "HTGLoggers plugin is not of the expected type! Disabling HTGVoteKick plugin.");
    }
}
```
#### Notes
Ensure that you have the HTGLoggers plugin installed and enabled before calling the API methods.
The log file will be created in the HTGLoggers data folder.
