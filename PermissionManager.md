# PermissionManager
The PermissionManager is the manager that takes care of everything related to permissions, you can register, unregister & get permission instances from this class.

### Methods
#### attachClient(client)
This method will attach a client to the clients map, **note that this might be removed soon since it has no use**.
Example:
```java
Client client = ClientManager.getClient("Houston");
if(client != null){
    PermissionManager.attachClient(client);
}
```
#### detachClient(client)
This method will detach a client from the clients map, **note that this might be removed soon since it has no use**.
Example:
```java
Client client = ClientManager.getClient("Houston");
if(client != null){
    PermissionManager.detachClient(client);
    return;
}
System.out.println("Houston, we never existed.");
```
#### registerPermission(perm)
This method will register a new permission in the permissionMap of the server. When registered, you will be able to use that permission across your network.
Example:
```java
Permission perm = new Permission("core.launch.perm");
PermissionManager.registerPermission(perm);

// few methods later...
Client client = ClientManager.getClient("Houston");
client.attachPermission(PermissionManager.getPermission("core.launch.perm"));
```
#### unregisterPermission(perm)
This method will unregister a permission from the permissionMap of the server. When unregister, you won't be able to use that permission across your network and will also be removed from all clients & groups.
Example:
```java
Permission perm = PermissionManager.getPermission("core.launch.perm");
if(client.hasPermission(perm)){
    PermissionManager.unregisterPermission(perm); // or PermissionManager.unregisterPermission("core.launch.perm");
    client.sendMessage("[SERVER] > I don't think so.");
}
```
#### getPermissionMap()
This method will return the permissionMap of the server which holds all registered permissions.
Example:
```java
Map<String, Permission> pMap = PermissionMap.getPermissionMap();
Map<String, Client> cMap = ClientManager.getClientMap();
for(Permission perm : map.values()){
    Client client = MyPlugin.getRandomClient();
    client.detachPermission(perm);
    client.sendMessage("By the power of randomization, I forbit you from using : " + perm.name);
}
```
#### getPermission(name)
This method will return a Permission instance or a null if it can't be found with the given name.
Example:
```java
if(PermissionManager.getPermission("core.fun.allowed") != null){
    Server.broadcastMessage("[SERVER] > I changed my mind, you can have fun...for now...");
}else{
    Serrver.broadcastMessage("[SERVER] > So I started blasting....");
    MyPlugin.blastAllClients();
}