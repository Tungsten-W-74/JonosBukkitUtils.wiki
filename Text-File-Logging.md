# Text File Logging

Error logging is essential to countering bugs after publishing a plugin. Without it, it can be difficult to trace exceptions, since plenty of server owners won't be able to locate the console's stacktrace so easily. Keeping a generic log can also tell you what was going on before the error occurred without having to ask the server owner too much.

This section is pretty straight-forward. With the FileLogger class, you can:
- Create error log files using **new FileLogger(plugin).createErrorLog(exception)**
- Keep generic text logs, by assigning a new FileLogger to a field using **new FileLogger(plugin, String logTitle)**, then using that field to call **logger.log(String line)**

e.g.

    FileLogger logger = new FileLogger(plugin, "MinigameWins");
    logger.log(logger.getTimestampShort() + " Jono won the minigame");

All log names are time-stamped with the creation time, and are stored in your plugin's data folder