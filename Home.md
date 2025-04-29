Screenshots underneath install instructions.

# Installation
## Step 1 Discord Bot
Discord Setup
Written assuming you do not know discord bots and are setting this up for private deployment to your server

> 1. Register yourself at https://discord.com/developers/docs/intro
> 1. Create a new application
> 1. Instalation Settings
> 1. Instalation Context Uncheck User Installs and Leave Guid Install Checked
> 1. Install Link Set to None
> 1. Bot Settings
> 1. Give Bot a Name
> 1. Uncheck Public Bots
> 1. Uncheck if checked Require Oauth 2 Code Grant
> 1. Check: Presense Intent, Server Membrs Intent, Message Contentent Intent
> 1. Reset Token (Scroll Up)
> 1. Save this token as you will need it later
> 1. Install Bot
> 1. Go to OAuth2 and Scroll to OAuth2 URL Generator
> 1. In Scopes Select
> 1. application.commands (2nd column)
> 1. bot (3rd column)
> 1. In Bot Permisions Select
> 1. View Channels
> 1. Create Private Threads
> 1. Create Polls
> 1. Send Messages
> 1. Manage Threads
> 1. Send Messages in Threads
> 1. Read Message History
***Take Generated Link and Open it in a new window to install

## Step 2 Ping Program Setup

_Change Folder to opt:_

`cd /opt`

_Use git to clone the repository:_

`sudo git clone https://github.com/sctewa1/hll-discord-ping.git`

_Get in the newly created folder:_

`cd hll-discord-ping`

_Edit the config file _

`sudo vi config.jsonc or Nano config.jsonc`


```jsonc
{
    DISCORD_TOKEN: "<Bot token from Developer Portal>", // Discord bot token
    CHANNEL_ID: 1123556, // Channel ID for moderator chat
    API_BEARER_TOKEN: "DJANGO token from RCON", // API auth token
    API_BASE_URL: "http://rcon.example.com:8010", // Base URL of RCON API
    TIMEZONE: "Australia/Sydney", // Timezone for scheduled jobs

    SCHEDULED_JOB_1_TIME: "2345", // 24h format (HHMM)
    SCHEDULED_JOB_1_PING: 550, // Max ping for autokick

    SCHEDULED_JOB_2_TIME: "1512", 
    SCHEDULED_JOB_2_PING: 320,

    USER_ID: 1004,
    GROUP_ID: 1004,

    LOG_DIR: "/opt/ping_setter_hll/logs",
    HLL_DISCORD_UTILS_CONFIG: "/opt/hll_discord_utils/config.json",
    HLL_DISCORD_UTILS_DIR: "/opt/hll_discord_utils/"
}
```

## Step 3 Vote Bot restarter script
Create a restart script on the host for the map voting enforce to work
On the host machine (Debian/ubunto server), create a small script:

`cd /opt/hll_discord_utils/`

edit the file

`sudo vi restart_hll_utils.sh`

contents - 

```bash
#!/bin/bash
cd /opt/hll_discord_utils/
sudo docker compose down
sudo docker compose up -d
```



Make it executable:

`sudo chmod +x /opt/hll_discord_utils/restart_hll_utils.sh`

Time to run the container!

`docker compose up -d`

# example screenshots

![image](https://github.com/user-attachments/assets/ee38f851-544c-40bf-b31e-f856275f2141)


![image](https://github.com/user-attachments/assets/a2404151-48e6-424e-b742-4308e8a54b21)


![image](https://github.com/user-attachments/assets/d9268db0-21bf-4d81-9edb-fadc2be477cd)


lifting/changing/ping. -
![image](https://github.com/user-attachments/assets/1452b1aa-4ae0-4d6a-b5fd-daa81fd9780f)
