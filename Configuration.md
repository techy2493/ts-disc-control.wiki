# Configuring TS-Disc-Control

Configuring ts-disc-control has several required parameters and a  few optional ones. Find the descriptions below and a sample file with all settings including those which are optional

| Config Secion | Config Name        |Default Value     | Required | purpose |
|---------------|------------------- |------------------|----------|---------|
| sqlite        | filename           | database.sqlite3 | yes      | The filepath to the sqlite database file used to store registration information |
| discord       | token              |                  | yes      | The discord api token used to authenticate the bot from the developer poral |
| discord       | guild              |                  | yes      | The discord server Id (enable developer mode in discord client and right click server and copy id) |
| discord       | clientID           |                  | yes      | The OAuth ClientID for your bot from the discord developer poral |
| discord       | clientSecret       |                  | yes      | The OAuth ClientSecret for your bot the discord developer poral |
| teamspeak     | host               |                  | Yes      |          |
| teamspeak     | queryport          |                  | Yes      |          |
| teamspeak     | virtualServerId    |                  | Yes      |          |
| teamspeak     | username           |                  | Yes      |          |
| teamspeak     | password           |                  | Yes      |          |
| teamspeak     | welcomeMessageText | Hello! You seem to be new here. Please connect your discord account by logging in with the link below. | No             |          ||
|               |                    |                  | No       |          |
|               |                    |                  | No       |          |
|               |                    |                  | No       |          |
|               |                    |                  | No       |          |
```
{
  "database": {
    "sqlite": {
      "filename": "database.sqlite"
    }
  },
  "discord": {
    "token": "",
    "guild": "",
    "clientID": "",
    "clientSecret": ""
  },
  "teamspeak": {
    "host": "wc147.teamspeak3.com",
    "queryport": 10011,
    "virtualServerId": "1751",
    "username": "",
    "password": "",
    "welcomeMessageText": "Test Message."
  },
  "web": {
    "port": 8090,
    "baseUrl": "https://bot.techy.systems",
    "clientBaseUrl": "http://bot.techy.systems",
    "oAuthRedirect": "/redirect",
    "loginUrl": "/bot/login"
  }
}```