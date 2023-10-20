# Notify
The Notify module shows player if an service starts, stopps end more

## Placeholders
```bash
%service_name% -> Displays the service name (e.g., MyService)
%service_node% -> Displays the node where the service is running
```

## Permissions
```bash
metacloud.notify
```

# CloudFlare
The Cloudflare module allows automatic creation of DNS Records in [Cloudflare](https://cloudflare.com/).

These can be made for any type of services - from BungeeCord to vanilla servers. It can handle multiple domains.
# Hub
The Hub module allows playern to connect to an lobby service by using `/hub`

# SyncProxy
The SyncProxy module manages the Motd, and the tab list header and footer.

## Placeholders
**For the MOTD**
```bash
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
```bash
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
***
# Signs
The sign system has a sorted, animated live-updating sign system
## Placeholders
```bash
%service_group_name% -> Displays the name of the service group to which the service belongs.
%service_name% -> Shows the name of the service.
%service_id% -> Displays the ID of the service.
%service_state% -> Indicates the current state of the service.
%online_players% -> Shows the current number of online players for the service.
%service_motd% -> Displays the Message of the Day (MOTD) for the service.
%max_players% -> Indicates the maximum number of players that the service can accommodate simultaneously.
%service_node% -> Shows the node where the service is currently running.
```

# NPC
The NPC module allows spawning of fake-players for server selection.

## Placeholders
**For the Inventory and displayname**
```bash
%group_name% -> Displays the name of a group.
%online_services% -> Indicates the number of services that are currently online within a group.
%max_players% -> Represents the maximum number of players that can be accommodated.
%online_players% -> Shows the current number of players who are online.
```
***
**For the Items**
```bash
%group_name% -> Displays the name of a group to which a service belongs.
%service_name% -> Shows the name of a specific service.
%max_players% -> Represents the maximum number of players that a particular service can accommodate.
%online_players% -> Indicates the current number of players who are online within a specific service.
%service_motd% -> Displays the Message of the Day (MOTD) for a specific service.
%service_node% -> Shows the node where a specific service is currently running.
%service_id% -> Displays the unique ID of a specific service.
```

