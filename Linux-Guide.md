# Requirements
- Node.js (v14 or newer)
  - Steps to install Node.js are in the following section.
- Your bot token and your bot in your server, both from [Initial Bot Steps](https://github.com/Chiitoi/Cherry/wiki/Initial-bot-steps)
- Some knowledge of Linux's command line interface

**NOTE:** This guide will assume Git is installed on your system.

# Node.js
Fetch the installation script for Node v14 with the following:
```shell
# Fetch the installation script
cd ~
curl -sL https://deb.nodesource.com/setup_14.x -o nodesource_setup.sh

# Install Node
sudo bash nodesource_setup.sh
sudo apt install nodejs

# Verify installation (OPTIONAL)
node -v

# (Output)
# v14.16.0
```

# Mods
Cherry has some modified versions available. They are minor enhancements that make Cherry better in a certain way. They are intended for specific use cases; so, not everyone may be interested in them. For most, classic Cherry is enough. But, for those are interested, mods exist. The following list is all of the available mods (including classic Cherry) and their respective clone commands:

* Classic - for **only one** portal  
`git clone --single-branch -b main https://github.com/Chiitoi/Cherry.git Cherry`
* Multiple Guilds - Cherry can run an invite check across multiple servers  
`git clone --single-branch -b mod/multiple-guilds https://github.com/Chiitoi/Cherry.git Cherry`
* Multiple Statuses - Cherry will rotate between (max 3) statuses every 10 minutes  
`git clone --single-branch -b mod/multiple-statuses https://github.com/Chiitoi/Cherry.git Cherry`

# Bot setup
- Navigate to the folder location where you like to keep the bot files.
- Clone the repository using the chosen clone command from earlier.
  - The `Cherry` at the end is just the name of the folder for the bot files. You may use any name here; if no name is provided, `Cherry` will be used as the name.

# The `.env` file
- Open Windows Explorer (WINDOWS + E)
- Navigate to your bot folder
- Open the file named `example.env` with the command `nano example.env`
- Edit the settings in the file with the values you'd like to use **(DO NOT PUT SPACES AFTER THE `=` SIGN OR THE COMMAS)**. Below is a list of the possible settings you may see: 
  - `BOT_CHANNEL_IDS` - channel IDs where non-admins can run commands from the **Utility** category, separated by commas (if multiple channel IDs are used).
  - `CATEGORY_IDS` - category channel IDs that your bot will check during an invite check, separated by commas (if multiple channel IDs are used).
  - `CHECK_CHANNEL_ID` - the channel ID that your bot will run the invite check in, a **single** channel ID.
  - `DEBUG` - either `true` or `false`, shows provided configuration.
  - `IGNORE_IDS` - channel IDs that your bot will ignore during an invite check, separated by commas (if multiple channel IDs are used).
  - `INTERVAL` - the time taken per request (in milliseconds), must be an integer from 1000 - 5000 **(LOWER = FASTER)**.
  - `LOG_CHANNEL_ID` - the channel ID that your bot post any rate limit issues in, a **single** channel ID.
  - `PREFIX` - your bot's prefix (must contain at least one special character, maximum length of 3 characters, and no spaces).
  - `PRESENCE_STATUS` - either `dnd`, `idle`, `invisible`, or `online`.
  - `SERVER_ID` - the server ID that your bot will run in, a **single** server ID.
  - `SERVER_IDS` - the server IDs that your bot will run in, separated by commas (if multiple server IDs are used). **(only used in mod/multiple-guilds)**
  - `STATUS` - your bot's status
  - `STATUS_1` - your bot's status **(only used in mod/multiple-statuses)**
  - `STATUS_2` - your bot's status **(only used in mod/multiple-statuses)**
  - `STATUS_3` - your bot's status **(only used in mod/multiple-statuses)**
  - `TOKEN` - your bot token.
  - `VALIDATE` - either `true` or `false`, validates provided configuration **(NOTE: This is a little buggy; so, please use it with caution)**.

- Once finished editing, press `CTRL+X` to save your changes
- When it asks `Save modified buffer?`, type `y`
- When it asks `File name to write:`, type `.env`
- When it asks `Save file under DIFFERENT NAME?`, type `y`

# Running your bot
Run the following commands:
```bash
npm install
npm run build
npm run start
```

You should see a message saying your bot is online!

# IMPORTANT THINGS TO NOTE
- It is up to you to maintain the `.env` file. If any categories or other channels change, it is your responsibility to reflect those changes in the `.env` file. To edit, follow the same process in the "The `.env` file" section.
- If any bot settings are incorrect, you will be notified.
- To update the bot, navigate to your bot folder and run the following commands:
```shell
git pull
npm run build
```
- You only have to run `npm run build` upon initial setup and on updates. To start the bot, just run `npm run start`. To stop, press `CTRL+C`. 