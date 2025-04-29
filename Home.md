Screenshots underneath install instructions.

# Installation
## Step 1 Discord Bot
Discord Setup
Written assuming you do not know discord bots and are setting this up for private deployment to your server

* * > > * * Register yourself at https://discord.com/developers/docs/intro
* * > > * * Create a new application
* * > > * * Instalation Settings
* * > > * * Instalation Context Uncheck User Installs and Leave Guid Install Checked
* * > > * * Install Link Set to None
* * > > * * Bot Settings
* * > > * * Give Bot a Name
* * > > * * Uncheck Public Bots
* * > > * * Uncheck if checked Require Oauth 2 Code Grant
* * > > * * Check: Presense Intent, Server Membrs Intent, Message Contentent Intent
* * > > * * Reset Token (Scroll Up)
* * > > * * Save this token as you will need it later
* * > > * * Install Bot
* * > > * * Go to OAuth2 and Scroll to OAuth2 URL Generator
* * > > * * In Scopes Select
* * > > * * application.commands (2nd column)
* * > > * * bot (3rd column)
* * > > * * In Bot Permisions Select
* * > > * * View Channels
* * > > * * Create Private Threads
* * > > * * Create Polls
* * > > * * Send Messages
* * > > * * Manage Threads
* * > > * * Send Messages in Threads
* * > > * * Read Message History
***Take Generated Link and Open it in a new window to install

## Step 2 Ping Program Setup

_Change Folder to opt:_
cd /opt

_Use git to clone the repository:_
sudo git clone https://github.com/sctewa1/hll-discord-ping.git

_Get in the newly created folder:_
cd hll-discord-ping

_Edit the config file _

sudo vi config.jsonc or Nano config.jsonc

{
    DISCORD_TOKEN: "<Bot token from Developer Portal",
    CHANNEL_ID: 1123556, (i changed this to be moderator chat)

    API_BEARER_TOKEN: "DJANGO token from RCON",
    API_BASE_URL: "RCON Mainpage ending in :8010",
    TIMEZONE: "Australia/Sydney",
    SCHEDULED_JOB_1_TIME: "2345",
    SCHEDULED_JOB_1_PING: 550,
    SCHEDULED_JOB_2_TIME: "1512",
    SCHEDULED_JOB_2_PING: 320,
    USER_ID: 1004,
    GROUP_ID: 1004,
    LOG_DIR: "/opt/ping_setter_hll/logs",
    "HLL_DISCORD_UTILS_CONFIG": "/opt/hll_discord_utils/config.json",
    "HLL_DISCORD_UTILS_DIR": "/opt/hll_discord_utils/"
}

Time to run the container!

docker compose up -d


example screenshots
![image](https://github.com/user-attachments/assets/ee38f851-544c-40bf-b31e-f856275f2141)


![image](https://github.com/user-attachments/assets/a2404151-48e6-424e-b742-4308e8a54b21)


![image](https://github.com/user-attachments/assets/d9268db0-21bf-4d81-9edb-fadc2be477cd)


lifting/changing/ping. -
![image](https://github.com/user-attachments/assets/1452b1aa-4ae0-4d6a-b5fd-daa81fd9780f)
