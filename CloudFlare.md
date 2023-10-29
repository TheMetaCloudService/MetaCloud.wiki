# CloudFlare
The Cloudflare module allows automatic creation of DNS Records in [Cloudflare](https://cloudflare.com/).


## Default config
```json
{
  "email": "me@example.com",
  "domain": "example.com",
  "apiToken": "your_api_token",
  "zoneID": "your_zone_id",
  "groups": [
    {
      "group": "Proxy",
      "sub": "@",
      "priority": 1,
      "weight": 1
    }
  ]
}
```