## Usings
Add the next usings to your class:

`using SFLog;`

`using SFLog.Enums;`

## Set Logs Folder Name
To set the logs folder name use the following code:

`Log.SetLogsFolderName("AppLogs");`

The default logs folder name is **logs**, so if the logs folder name is not set, the created logs folder will have the name **logs**.

## Set Log File Name
To set the log file name use the following code:

`Log.SetLogFileName("appLog");`

A daily file will be created, for example **appLog_20180121.log**.
The default log file name is **log**, so if the log name is not set, the daily created file will be for example **log_20180121.log**.

## Set Log Level
To set the log level use the following code:

`Log.SetLogLevel(LogLevel.Debug);`

Exists four possible levels, available in the enum LogLevel:

`    public enum LogLevel`
    `{`
        `Debug,`
        `Info,`
        `Warn,`
        `Error`
    `}`
* **Debug**: is logged debug, info, warn and error messages;
* **Info**: is logged info, warn and error messages;
* **Warn**: is logged warn and error messages;
* **Error**: is logged only error messages;

## Write Debug Message
To write a debug message use one of the following lines of code:

`Log.Debug(this, "MethodName", "This is a debug message");`

`Log.Debug(typeof(ClassName), "MethodName", "This is a debug message");`

## Write Info Message
To write a info message use one of the following lines of code:

`Log.Info(this, "MethodName", "This is a info message");`

`Log.Info(typeof(ClassName), "MethodName", "This is a info message");`

## Write Warn Message
To write a warn message use one of the following lines of code:

`Log.Warn(this, "MethodName", "This is a warn message");`

`Log.Warn(typeof(ClassName), "MethodName", "This is a warn message");`

## Write Error Message
To write a error message use one of the following lines of code:

`Log.Error(this, "MethodName", new Exception("This is a error message"));`

`Log.Error(typeof(ClassName), "MethodName", new Exception("This is a error message"));`