# VersionDemoBuild3
> This version is still being developed. You cannot download this version anywhere for now and this page's content is subject to change in the future.

> Global Expire Date: 2/18/2024. 
> After this date, this version will no longer be usable.

## Built-in Variables/Values
### true
### false
### n
**n** is simply a value that represents nothing.

## Normal Commands
### setPermission(target -> string)=(value -> bool?)
Sets the permission (**`value`**) of **`target`**.

Ex: setPermission(AppClose)=n
The variable that goes after the equal sign is the permission to set the target to (AppClose).
### startURL=?
You can use this command to start a url.

Ex: startURL=https://youtube.com
### setValue()=n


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
## Math Commands
### Math\<Add\>
Adds two numbers then prints the results.
Ex: Math\<Add\>=2:4

Output: 6

_The char ':' is a number separator._
### Math\<Subtract\>
Subtracts two numbers then prints the results.
Ex: Math\<Subtract\>=2:4

Output: 2

_The char ':' is a number separator._
### Math\<Multiply\>
Multiplies two numbers then prints the results.
Ex: Math\<Multiply\>=2:4

Output: 8

_The char ':' is a number separator._
### Math\<Divide\>
Divides two numbers then prints the results.
Ex: Math\<Add\>=2:4

Output: 2

_The char ':' is a number separator._
### Math\<EvenNumber?\>

> This command member has an issue. View the issue [here](https://github.com/ItsAllMild/QA/issues/1).

> **_Deprecated_**

Returns true if the given number is even, otherwise returns false is the given number is odd or has a decimal.
Ex: Math\<EvenNumber\>=4

Output: true

### OpenCalculator()
> 🔒: Uses Program Files. (MyDriver:\Program Files)

Opens the calculator app you use in windows normally.

### OpenProgramFile()
> 🔒: Uses Program Files. (MyDriver:\Program Files)

Opens the Program Files that your computer uses within the contents of that folder.

***
## Add-ons
### YouTube (Add-on)
### YouTube\<Open\>
Opens YouTube Quickly.

### YouTube\<Search\>=(content -> string)
Searches for the given **`content`**.

***
## Modifiers
### openAdvanced
**openAdvanced** is a modifier to advance explanation to any errors that occurs in the command line.
This modifier goes after the command line.

### mute
**mute** is a modifier to mute any errors that occurs in the command line and rather turn them into a success process.
This modifier goes after the command line.

### $
This symbol is a comment. Anything behind this symbol will get ignored.
***
## Delegate Data
`driveLocation=n` $ Tells the application where your primary driver is located/named.
`absoluteVersion=VersionDemoBuild2` $ Tells the application what version this application is in. This should NOT be edited.
***
## Issues
> None
***
