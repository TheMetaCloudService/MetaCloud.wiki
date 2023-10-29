# Permission
To change the permission of players, a rank / permission can also be given for a certain time.

## Default Config

```json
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