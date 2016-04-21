### Create command from the editor
* Attach the 'DevConsole CommandCreator' component to the same object that is holding the 'DevConsole' component
* Press the "Create Command" button:

![Create Command button](http://i.imgur.com/nI6mXKE.png)
* Fill out the form and press the "Create Command" button in the form:

![Create Command form](http://i.imgur.com/ti9r3sh.png)
* Attach the command to the object that is holding the 'DevConsole' component from "Add Component" -> "DevConsole\Commands\nameofcommand"
* Edit the newly created script file

### Printing to console
```csharp
DevConsole.Print("string to print");
```
### Add Command
```csharp
DevConsole.AddCommand("command", "description", Method);
```
* First argument is the name of the command. This is the text must written in the console to call the command
* Second argument is the description of the command
* Third argument is a method of the type string, that takes a string as argument. What is returned by the string, is printed in the console
* (OPTIONAL) Fourth argument is help text (string). It is what is shown when the player types `help <command>`

###Dynamically calling a command
Calling a command from code
```csharp
DevConsole.Eval(cmd);
```
Where cmd is a string, like the user would have typed it into the console. 

This returns the output of this command (useful if you want people to be able to use console commands from say, a chat window, where if they prepend a "/" it's evaluated by the console, and then you print what this returns in that window).


