# GroupManager
The GroupManager is the manager that takes care of everything related to groups, you can register, unregister & get group instances.

### Methods
#### registerGroup(group)
This method will register a new group in the groupMap. When registered, you will be able to attach them to clients or whatever you want that requires a group.
Example:
```java
Group group = Group.newBuilder()
    .setName("Default")
    .setTag("Def")
    .setPriority(1)
    .setInvisible(false)
    .setPermissions(permissionMap)
    .build();
GroupManager.registerGroup(group);
// outputs : {group} group has been registered.
```
#### getGroupMap()
This method will return a `Map<String, Group>` which is the groupMap of the manager.
Example
```java
Map<String, Group> registeredGroups = GroupManager.getGroupMap();
Permission perm = PermissionManager.getPermission("test");
for(Group group : registeredGroups.values()){
    group.permissionMap.put(perm.name, perm); // will soon be replaced with group.attachPermission(Permission perm);
}
```
#### getGroup(name)
This method will return a Group instance related to the given name or null if there are no group with the given name.
Example
```java
Group adminGroup = GroupManager.getGroup("Admin");
if(adminGroup == null){
    System.out.println("Houston, we have a problem.");
    return;
}
client.group = adminGroup;
```
#### unregisterGroup(group)
This method will unregister a group from the groupMap, soon, when removing a group that other clients might have will result with them getting the default group.
Exmaple
```java
public void annihilateAllFunGroups(){
    Group group = GroupManager.getGroup("SuperFunGroup");
    if(group != null){
        GroupManager.unregisterGroup(group); // or GroupManager.unregisterGroup("SuperFunGroup");
        return;
    }
    System.out.println("Fun was never allowed anyway.");
}