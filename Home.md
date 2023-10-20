# Requirements
**minimal requirements:**

* Java 17
* Linux/Windows server with a minimum of 3GB Memory and 2 vCores
* Internet connection

**recommended requirements:**

* Java 17
* Linux/Windows server with a minimum of 8GB Memory and 4 vCores
* Internet connection


## Permissions
```bash
metacloud.command.* -> for all commands
metacloud.command.cloud -> for using the /cloud command
metacloud.command.service -> for using the /service command
metacloud.bypass.connection.maintenance -> join on the network when it is in maintenance
metacloud.bypass.connection.full -> join on the network when it is full
metacloud.notify -> see ingame if services are starting or stopping [need: Notify-module]
```

# Installation
+ Update & upgrade your server
```bash
  apt-get update && apt-get upgrade -y
```
+ Download the zip data
```bash
  wget https://metacloudservice.eu/download/metacloud-latest.zip
```
 + Unzip the **metacloud-latest.zip** in your folder
```bash
unzip metacloud-latest.zip
```
 + give the **start.sh** permission and start them
```bash
chmod +u start.sh
./start.sh
```
    