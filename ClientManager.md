# ClientManager
The ClientManager is the manager that takes care of everything related to clients.

### Methods
#### getClientMap()
This method will return the `Map<String, Client>` map of the registered clients in the server.
Example
```java
Map<String, Client> clients = ClientManager.getClientMap();
for(Client client : clients.values()){
    if(client.hasPermission("core.mercy")){
        client.sendMessage("[SERVER] > Maybe next time.);
    }else{
        client.sendMessage("[SERVER] > BE BLASED!");
        MyPlugin.blastClient(client);
    }
}
```
#### getClient(username)
This method will return the Client that has the `username` as username or null if it can't find any client.
Example:
```java
Client houston = ClientManager.getClient("Houston");
if(houston == null){
    Server.broadcastMessage("[SERVER] > No launch for today guys.");
}else{
    Server.broadcastMessage("[SERVER] > Hope you are all hyped for today's launch!");
}
```
#### getClientById(id)
This method will return the Client that has the the channel's ID supplied in the method. Client's ID are their `Channel's ID.toString()`. It will return null if it can't find any client.
Example:
```java
Client astronaut = ClientManager.getClientById(ctx.channel.id.toString());
if(astronaut == null){
    astronaut = Client.newBuilder()
    // etc...
}else{
    astronaut.sendMessage("Welcome back!");
}
```
#### registerClient(client)
This method will register a new client in the clientMap of the server. You must supply a client object for it to work.
Example:
```java
public void registerAndBlast(Client client){
    ClientManager.registerClient(client);
    MyPlugin.blastClient(client);
    client.sendMessage("[SERVER] > You're welcome.");
}
```
#### unregisterClient(client)
This method will unregister a client from the clientMap of the server. Usually, you should only use this in the client gets disconnected for a reason or another. The server will handle it by itself but you can always, for other reasons, unregister the client.
Example
```java
Client client = ClientManager.getClient("testClient");
client.sendMessage("[SERVER] > I don't like you.");
ClientManager.unregisterClient(client); //  or ClientManager.unregisterClient("testClient").
System.out.println("He left.");
```