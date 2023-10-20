# SyncProxy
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
***
## configuration
```bash
{
  "configuration": [
    {
      "targetGroup": "Bungee",
      "motdEnabled": true,
      "tabEnabled": true,
      "maintenancen": [
        {
          "protocol": "§8▷ §c§lMaintenance",
          "firstline": "§8► §b§lMeta§3§lCloud §8▷ §7Ready §ffor §7Future §8• §f§l1.16-1.20.✘",
          "secondline": "§8➥ ✎ §7We are in §f§lMAINTENANCE §8| §8◣ §b§l%proxy_name% §8◥",
          "playerinfos": [
            "",
            "§8► §b§lMeta§3§lCloud §8▷ §7Ready §ffor §7Future",
            "",
            "  Our Discord §8▷ §b4kKEcaP9WC",
            "  Developed by §8▷ §b§lRauchigesEtwas",
            ""
          ]
        },
        {
          "protocol": "§8▷ §c§lMaintenance",
          "firstline": "§8► §b§lMeta§3§lCloud §8▷ §7Ready §ffor §7Future §8• §f§l1.16-1.20.✘",
          "secondline": "§8➥ ✂ §7Download this §fCloudsystem §7on §b§lSPIGOT§3§lMC",
          "playerinfos": [
            "",
            "§8► §b§lMeta§3§lCloud §8▷ §7Ready §ffor §7Future",
            "",
            "  Our Discord §8▷ §b4kKEcaP9WC",
            "  Developed by §8▷ §b§lRauchigesEtwas",
            ""
          ]
        }
      ],
      "defaults": [
        {
          "protocol": "§8▷ §b§l%online_players%§8/§b§l%max_players%",
          "firstline": "§8► §b§lMeta§3§lCloud §8▷ §7Ready §ffor §7Future §8• §f§l1.16-1.20.✘",
          "secondline": "§8➥ ✂ §7Download this §fCloudsystem §7on §b§lSPIGOT§3§lMC",
          "playerinfos": [
            "",
            "§8► §b§lMeta§3§lCloud §8▷ §7Ready §ffor §7Future",
            "",
            "  Our Discord §8▷ §b§l4kKEcaP9WC",
            "  Developed by §8▷ §b§lRauchigesEtwas",
            ""
          ]
        },
        {
          "protocol": "§8▷ §b§l%online_players%§8/§b§l%max_players%",
          "firstline": "§8► §b§lMeta§3§lCloud §8▷ §7Ready §ffor §7Future §8• §f§l1.16-1.20.✘",
          "secondline": "§8➥ ✎ §7The network now §f§lONLINE §8| §8◣ §b§l%proxy_name% §8◥",
          "playerinfos": [
            "",
            "§8► §b§lMeta§3§lCloud §8▷ §7Ready §ffor §7Futuree",
            "",
            "  Our Discord §8▷ §b§l4kKEcaP9WC",
            "  Developed by §8▷ §b§lRauchigesEtwas",
            ""
          ]
        }
      ],
      "tablist": [
        {
          "header": "\n      §8► §b§lMeta§3§lCloud §8▷ §7Ready §ffor §7Future §8• §b§l%online_players% §7/ §3§l%max_players% §8◄      \n   §8► §7Your current server §8▷ §b§l%service_name% §8◄   \n",
          "footer": "\n        §8► §7Discord §8▷ §b§ldiscord.gg/§3§l4kKEcaP9WC §8◄       \n§8► §7Developer §8▷ §b§lReauchiges§3§lEtwas §8◄\n"
        },
        {
          "header": "\n      §8► §b§lMeta§3§lCloud §8▷ §7Ready §ffor §7Future §8• §b§l%online_players% §7/ §3§l%max_players% §8◄      \n   §8► §7Your current proxy §8▷ §b§l%proxy_name% §8◄   \n",
          "footer": "\n        §8► §7Discord §8▷ §b§ldiscord.gg/§3§l4kKEcaP9WC §8◄       \n§8► §7Website §8▷ §b§lmetacloud§3§lservice.eu §8◄\n"
        }
      ]
    }
  ]
}
```





# Permission
## config
```bash
{
  "groups": [
    {
      "group": "admin",
      "isDefault": false,
      "tagPower": 0,
      "prefix": "§cAdmin §8| §7",
      "suffix": "",
      "permissions": [
        {
          "permission": "*",
          "able": true,
          "time": "LIFETIME"
        }
      ],
      "included": [
        {
          "group": "member",
          "time": "LIFETIME"
        }
      ]
    },
    {
      "group": "member",
      "isDefault": true,
      "tagPower": 99,
      "prefix": "§eMember §8| §7",
      "suffix": "",
      "permissions": [],
      "included": []
    }
  ],
  "players": []
}
```
# Signs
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
## Configuration

```bash
{
  "configurations": [
    {
      "targetGroup": "Lobby",
      "hideFull": true,
      "useKnockBack": true,
      "knockbackDistance": 1.0,
      "knockbackStrength": 0.8,
      "empty": [
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§bEMPTY §8| §b§l✔",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "green_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§3E§bMPTY §8| §b§l✔",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "green_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§bE§3M§bPTY §8| §b§l✔",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "green_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§bEM§3P§bTY §8| §b§l✔",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "green_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§bEMP§3T§bY §8| §b§l✔",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "green_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§bEMPT§3Y §8| §b§l✔",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "green_glazed_terracotta",
          "glowColor": ""
        }
      ],
      "online": [
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§bLOBBY §8| §b§l✔",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "lime_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§3L§bOBBY §8| §b§l✔",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "lime_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§bL§3O§bBBY §8| §b§l✔",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "lime_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§bLO§3B§bBY §8| §b§l✔",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "lime_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§bLOB§3B§bY §8| §b§l✔",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "lime_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§bLOBB§3Y §8| §b§l✔",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "lime_glazed_terracotta",
          "glowColor": ""
        }
      ],
      "full": [
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§eVIP §8| §e§l✘",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "yellow_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§6V§eIP §8| §e§l✘",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "yellow_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§eV§6I§eP §8| §e§l✘",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "yellow_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "§8► §7%service_name% §8◄",
            "§eVI§6P §8| §e§l✘",
            "%service_motd%",
            "§8• §7%online_players% / %max_players% §8•"
          ],
          "itemID": "yellow_glazed_terracotta",
          "glowColor": ""
        }
      ],
      "maintenance": [
        {
          "lines": [
            "",
            "§8► §7%service_group_name% §8◄",
            "§cMAINTENANCE",
            ""
          ],
          "itemID": "red_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "§8► §7%service_group_name% §8◄",
            "§4M§cAINTENANCE",
            ""
          ],
          "itemID": "red_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "§8► §7%service_group_name% §8◄",
            "§cM§4A§cINTENANCE",
            ""
          ],
          "itemID": "red_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "§8► §7%service_group_name% §8◄",
            "§cMA§4I§cNTENANCE",
            ""
          ],
          "itemID": "red_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "§8► §7%service_group_name% §8◄",
            "§cMAI§4N§cTENANCE",
            ""
          ],
          "itemID": "red_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "§8► §7%service_group_name% §8◄",
            "§cMAIN§4T§cENANCE",
            ""
          ],
          "itemID": "red_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "§8► §7%service_group_name% §8◄",
            "§cMAINT§4E§cNANCE",
            ""
          ],
          "itemID": "red_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "§8► §7%service_group_name% §8◄",
            "§cMAINTE§4N§cANCE",
            ""
          ],
          "itemID": "red_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "§8► §7%service_group_name% §8◄",
            "§cMAINTEN§4A§cNCE",
            ""
          ],
          "itemID": "red_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "§8► §7%service_group_name% §8◄",
            "§cMAINTENA§4N§cCE",
            ""
          ],
          "itemID": "red_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "§8► §7%service_group_name% §8◄",
            "§cMAINTENAN§4C§cE",
            ""
          ],
          "itemID": "red_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "§8► §7%service_group_name% §8◄",
            "§cMAINTENANC§4E",
            ""
          ],
          "itemID": "red_glazed_terracotta",
          "glowColor": ""
        }
      ],
      "searching": [
        {
          "lines": [
            "",
            "searching for Services",
            "§co O o",
            ""
          ],
          "itemID": "gray_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "searching for Services",
            "§co o O",
            ""
          ],
          "itemID": "gray_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "searching for Services",
            "§co O o",
            ""
          ],
          "itemID": "gray_glazed_terracotta",
          "glowColor": ""
        },
        {
          "lines": [
            "",
            "searching for Services",
            "§cO o o",
            ""
          ],
          "itemID": "gray_glazed_terracotta",
          "glowColor": ""
        }
      ]
    }
  ]
}
```

# NPC
## Placeholders
**For the Inventory and displayname**
```bash
%group_name% -> Displays the name of a group.
%online_services% -> Indicates the number of services that are currently online within a group.
%max_players% -> Represents the maximum number of players that can be accommodated.
%online_players% -> Shows the current number of players who are online.
```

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

