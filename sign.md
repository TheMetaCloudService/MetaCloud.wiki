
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

## Default Config
```json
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