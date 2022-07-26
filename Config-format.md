# Config type definition
```
{
  "roles": {
    "admin": string[]
  },
  "express": {
    "url": string,
    "port": number,
    "secret": string,
    "frontend": string | undefined
  },
  "steam": {
    "apiKey": string
  },
  "mumble": {
    "username": string,
    "ip": string,
    "tags": { [channelId: number]: { [className: string]: number } }
  },
  "ipCheck": {
    "url": "http://check.getipintel.net/check.php",
    "email": string
  },
  "tf2": {
    "maps": [],
    "servers": [
      {
        "name": string,
        "ip": string,
        "rcon": string
      }
    ]
  }
}
```
## roles
A list of steamIds (steamID64) in string form who should have admin.

## express
* url: The url of the server
* port: The port to run on
* secret: A string to use for encoding session tokens
* frontend: Optional string if the frontend code is running from another server (useful in development)

## steam
* apiKey: Register a [steam web api key](https://steamcommunity.com/dev/apikey) for enabling steam login

## mumble
* username: Name bot should use in mumble
* ip: Mumble address prefixed with "mumble://" protocol
* tags: A map converting mumble channels to draft tags
  * Class names in [scout, soldier, pyro, demoman, heavy, engineer, medic, sniper, spy]
  * Number indicates skill level from 0-3
    * Will make modular eventually /shrug

## ipCheck
* url: Currently works with only the listed VPN checker
* email: Requires a valid email to submit requests

## tf2
* maps: Array of map names
* servers: Array of server entries:
  * name: A friendly name for the UI
  * ip: Server address
  * rcon: Rcon password