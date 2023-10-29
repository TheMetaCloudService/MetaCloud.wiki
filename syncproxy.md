# SyncProxy
The SyncProxy module manages the Motd, and the tab list header and footer.

## Placeholders
**For the MOTD**
```java
%proxy_name% -> Displays the name of the proxy service (e.g., Proxy#1)
%proxy_node% - >Shows the node where the proxy is running
%proxy_group% -> Shows the name of the proxy group
%memory% -> Shows the current memory usage of the service
%max_memory% -> Displays the maximum available memory for the service
%online_players% -> Shows the current number of online players
%max_players% -> Displays the maximum number of players who can log in
```
***
**For the Tablist**
```java
%service_name% -> Displays the service name (e.g., MyService)
%time% -> Shows the current time or a timestamp
%memory% -> Shows the current memory usage of the service
%max_memory% -> Displays the maximum available memory for the service
%proxy_node% -> Shows the node where the proxy is running
%cloud_version% -> Displays the version of the cloud platform
%service_node% -> Displays the node where the service is running
%service_group_name% -> Shows the name of the service group to which the service belongs
%proxy_name% -> Displays the name of the proxy service (e.g., Proxy#1)
%online_players% -> Shows the current number of online players
%max_players% -> Displays the maximum number of players who can log in
%player_ping% -> Shows the player's ping time
%player_name% -> Displays the player's name
%player_playtime% -> Displays the player's playtime
%player_uuid% -> Displays the player's UUID (Unique Identifier)
%proxy_group_name% -> Shows the name of the proxy group
%proxy_id% -> Displays the ID of the proxy
%service_id% -> Shows the ID of the service
```


# Permission
The CloudPerms module provides access in Minecraft to the internal Permission Management of Metacloud just like any other permission plugin