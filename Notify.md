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

## Default Config
```json
{
  "servicePrepared": "§8[§b▷§8] §7service: §e%service_name% §7was §bPrepared §8| §b%service_node%",
  "serviceConnected": "§8[§a▷§8] §7service: §a%service_name% §7was §aconnected §8| §b%service_node%",
  "serviceDiconnected": "§8[§c◁§8] §7service: §c%service_name% §7was §cdisconnected",
  "serviceLaunch": "§8[§e▷§8] §7service: §e%service_name% §7was §eLaunched §8| §b%service_node%",
  "proxiedServicePrepared": "§8[§b▷§8] §7proxy: §e%service_name% §7was §bPrepared §8| §b%service_node%",
  "proxiedServiceConnected": "§8[§a▷§8] §7proxy: §a%service_name% §7was §aconnected §8| §b%service_node%",
  "proxiedServiceDiconnected": "§8[§c◁§8] §7proxy: §c%service_name% §7was §cdisconnected",
  "proxiedServiceLaunch": "§8[§b▷§8] §7proxy: §e%service_name% §7was §eLaunched §8| §b%service_node%"
}
```
