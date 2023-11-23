# VersionDemoBuild1

## Built-in Variables/Values
### true
### false
### n
**n** is simply a value that represents nothing.

## Normal Commands
### setPermission()
You can use setPermission() to set a controls permission.

Ex: setPermission(AppClose)=n
The variable that goes after the equal sign is the permission to set the target to (AppClose).
### startURL=?
You can use this command to start a url.

Ex: startURL=https://youtube.com
### setValue()=n
> **_Deprecated_**

### ConnectToPort()
Connects to an available port then returns data of that port.
> **_Deprecated_**

### print=""
A command that allows you to print a message raw by simply typing a message within the quotes.

Ex: print="Hi GitHub!"

Output: Hi GitHub!

### call=""
A command that calls a custom service.
Put a custom service's name within the quotes to run the content in the service.

Ex: call="a"

(a's content is "closeApp()")

If you cannot use this command, go to the "Custom Services" tab, and run commands, create, or edit commands manually.
> **Search Source: "Custom Service" (Tab)**
***
## Modifiers
### openAdvanced
**openAdvanced** is a modifier to advance explanation to any errors that occurs in the command line.
This modifier goes after the command line.

### mute
**mute** is a modifier to mute any errors that occurs in the command line and rather turn them into a success process.
This modifier goes after the command line.
***
## Issues
> #1 - https://github.com/ItsAllMild/QA/issues/1
***
