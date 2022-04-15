# CommandManager

The CommandManager is the manager that takes care of everything related to commands, you can register, unregister & get command instances from this class.

### Methods

#### registerCommand()
This method will register a command in the server, you will pass a Command instance to this method for it to work.
Example
```java
Command cmdTest = new TestCommand("test", "core.cmd.test");
CommandManager.registerCommand(cmdTest);
```
#### unregisterCommand(cmd)
This method will unregister a command from the server, you can pass the name of the command or it's instance.
Example
```java
CommandManager.unregisterCommand("test");
//or
Map<String, Command> cmdMap = CommandManager.getCommandMap();
for(Command cmd : cmdMap.values()){
    CommandManager.unregisterCommand(cmd);
}
```
#### getCommand(name)
This method will return a Command instance (if found, or else null) from it's name.
Example:
```java
Command cmdTest = CommandManager.getCommand("test");
if(cmdTest != null){
    System.out.println("test command was registered!");
}else{
    System.out.println("Houston, we have a problem.");
}
```
