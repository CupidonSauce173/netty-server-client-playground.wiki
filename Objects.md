## Objects

### Client
The client class defines a client for each channels connected to the netty server. You can create them with their `Client.newBuilder()` method only.
Here's an example of how to create a client.

```java
// channel being a io.netty.channel.Channel instance.
Client client = Client.newBuilder()
        .setDisplayName(username) // Display name in the chat.
        .setGroup(GroupManager.getGroup("Default")) // Group attached to the client
        .setChannel(channel) // Netty channel 
        .build(); // Build to a Client object.
```

When you are done creating the new client object, you need to register it via the `ClientManager.registerClient();` method as shown below.
```java
ClientManager.registerClient(client);
```

And lastly, if you wish to register the player in the PermissionManager, you need to use `PermissionManager.attachClient(client);` method.
```java
PermissionManager.attachClient(client);
```

### Methods

There are few methods in the Client to make it easier to handle the object, here is a list of all methods with their description and an example of how to use them.

#### sendMessage(msg);
The `client.sendMessage(msg);` method is used to send a string message to the client, it will call it's channel and `.writeAndFlush(msg);` to the client.
Example: 
```java
public void NotifyClients(Client[] clients){
    for(Client client : clients){
        client.sendMessage("You've been notified!"); // the client receives a string message "You've been notified!"
    }
}
```

#### attachPermission(perm)
The `client.attachPermission(perm);` method will attach a new Permission object to the client's permissionMap. You need to supply a Permission object or a string representing the name of the permission. Once attached, the client will now have the permission x to do y action.
Example:
```java
public void processPurchase(Client client, Gift gift){
    Permission perm = PermissionManager.getPermission(gift.name + "core.permission");
    if(perm != null){
        client.attachPermission(perm); // Will add directly the permission object to the permissionMap.
        client.attachPermission("use.permission.core.command"); // Will try to look up for "use.permission.core.command" permisison and add it to the permissionMap.
    }
}
```

#### detachPermission(perm)
The `client.detachPermission(perm);` method will detach a permission from the permissionMap of the client. You need to supply the permission object or a string representing the name of the permission. Once detached, the client won't be able to execute y action.
Example:
```java
public void removeMailPermAllUsers(){
    Permission perm = PermissionManager.getPermission("mail.send.op");
    for (Client client : ClientManager.getClientMap().values()) {
        client.detachPermission("mail.send"); // Will directly remove the permission object from the permissionMap of the client.
        client.detachPermission(perm); // Will try to look up for "mail.send.op" permisison and remove it from the permissionMap.
    }
}
```

#### hasPermission(perm)
The `client.hasPermission(perm);` method will look if a client has the x permission in it's permissionMap or in it's group's permissionMap.
Example:
```java
public void accessAdminPortal(Client client){
    Permission perm = PermissionManager.getPermission();
    Boolean hasAccess = false;
    if(perm != null){
        hasAccess = client.hasPermission(perm);
    }else{
        hasAccess = client.hasPermission("core.portal.admin.access");
    }
    
    if(hasAccess){
        Portal.sendAdminPortal(client);
    }
}
```
You can always manipulate clients via the ClientManager, for more information, visit the page [ClientManager](https://github.com/CupidonSauce173/netty-server-client-playground/wiki/ClientManager).
### Command
The Command class will execute a block of code when a client `/{cmdName} [args]` calls it. It's fairly simple to create a new command and it doesn't require you to build it like a client.

You will need to create a new class that **extends Command** (`CupidonSauce173.objects.Command`), You'll be able to have it's constructor that you can just keep like it is and you'll be able to `@Override` the `registerExecutable(Client sender, String[] args)` method which executes when the class is called. You can access an example [here](https://github.com/CupidonSauce173/netty-server-client-playground/blob/main/Server/src/main/java/CupidonSauce173/test/TestCommand.java), the command is a broadcast command.

To register a command, you'll need to create a new Permission instance, register it, create a new instance of your class that **extends Command** and also register it via the CommandManager class.
Example
```java
public registerCommands(){
    Command testCommand = new TestCommand("test", "core.permission.test");
    Command broadcastCommand = new BroadcastCommand("broadcast", "core.permission.broadcast");
  
    CommandManager.registerCommand(testCommand); // Outputs: test command has been registered with permission [core.permission.test]
    CommandManager.registerCommand(broadcastCommand); // Outputs: broadcast command has been registered with permission [core.permission.broadcast]
}
```
**NOTE: The second argument when creating a new Command won't accept a String, ONLY a permission instance.**

### Methods

#### registerExecutable(Client sender, String[] args)
The `registerExecutable(sender, args);` method is used to execute a block of code when the instance of the class is called by a client. 

[See more in the CommandManager page](https://github.com/CupidonSauce173/netty-server-client-playground/wiki/CommandManager)

### Group
The group class is used to merge multiple features together without spreading them across the clients every times they join, instead of adding 20 permissions for each users, you can just add a group having those 20 permissions.

You can create a new group by using it's `Group.newBuilder();` method.
Example:
```java
Group defaultGroup = Group.newBuilder()
    .setName("Default") // Name of the group
    .setTag("[Def]") // Tag shown next to the client in the chat
    .setPriority(0) // Priority (lower = most important), defines the front's group.
    .setPermissions(permissionMap) // List of permissions attached to the group.
    .setInvisible(false) // If the group is invisible in chat.
    .build(); // Build the group to get a Group class.
```
When you are done creating your Group instance, you need to register the group with the GroupManager like this:
```java
GroupManager.registerGroup(defaultGroup);
```
[See more in the GroupManager page](https://github.com/CupidonSauce173/netty-server-client-playground/wiki/GroupManager)

### Permission
Permission instances are very simple objects that contains a string for the name. They are used by the clients, commands & groups to know whenever a client can perform an action. You can simply create a new Permission by `Permission perm = new Permission("permission.core");`, you then need to register it in the permissionMap of the PermissionManager like that : `PermissionManager.registerPermission(perm);`. You can then use this permission in your clients, commands are groups.

[See more in the PermissionManager page](https://github.com/CupidonSauce173/netty-server-client-playground/wiki/PermissionManager)

