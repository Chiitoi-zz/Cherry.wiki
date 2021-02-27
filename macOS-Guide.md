# Node.js
- [Install Node.js](https://nodejs.org) (v14 or newer)
  - The recommended option will work just fine for this bot; however, you are more than welcome to install the latest version available.

# Getting Cherry
- Open Terminal **(keep it open during this entire process)**
- Navigate to the folder location where you like to keep the bot files
- Clone the repository using `git clone https://github.com/Chiitoi/Cherry.git Cherry`
  - The `Cherry` at the end is just the name of the folder for the bot files. You may use any name here; if no name is provided, `Cherry` will be used as the name.

# Bot Settings
- Open Finder
- Navigate to your bot folder
- Open the file named `example.env` with the command `nano example.env`
- Edit the below settings in the file with the values you'd like to use **(DO NOT PUT SPACES AFTER THE `=` SIGN OR THE COMMAS)**
  - `ACTIVITY_NAME` - the activity name for the bot's custom status, maximum length is 40 characters
  - `ACTIVITY_TYPE` - one of `listening to`, `playing`, or `watching`
  - `BOT_CHANNEL_IDS` - channel IDs where non-admins can run commands from the **Utility** category, separated by commas (if multiple channel IDs are used)
  - `CATEGORY_IDS` - category channel IDs that your bot will check during an invite check, separated by commas (if multiple channel IDs are used)
  - `CHECK_CHANNEL_ID` - the channel ID that your bot will run the invite check in, a **single** channel ID
  - `IGNORE_IDS` - channel IDs that your bot will ignore during an invite check, separated by commas (if multiple channel IDs are used)
  - `INTERVAL` - the time taken per request (in milliseconds), must be an integer from 1000 - 5000 **(LOWER = FASTER)**
  - `LOG_CHANNEL_ID` - the channel ID that your bot post any rate limit issues in, a **single** channel ID
  - `PREFIX` - your bot's prefix (must contain at least one special character, maximum length of 3 characters, and no spaces)
  - `SERVER_ID` - the server ID that your bot will run in, a **single** server ID
  - `TOKEN` - your bot token
- Once finished editing, press `CTRL+X` to save your changes
- When it asks `Save modified buffer?`, type `y`
- When it asks `File name to write:`, type `.env`
- When it asks `Save file under DIFFERENT NAME?`, type `y`

# Running the bot
- Open Terminal
- Navigate to the folder location where you like to keep the bot files
- Run the following commands:
```bash
npm install # Installs required dependencies
npm run build # Compiles bot code
npm run start # Starts bot
```

You should see a message saying your bot is online!

# IMPORTANT THINGS TO NOTE
- It is up to you to maintain the `.env` file. If any categories or other channels change, it is your responsibility to reflect those changes in the `.env` file. To edit, follow the same process in the "Bot Settings" section.
- If any bot settings are incorrect, you will be notified and the bot will shut down
- To update the bot, navigate to your bot folder and run the following commands:
```shell
git pull # Fetches updates
npm run build # Compiles bot code
```
- You only have to run `npm run build` upon initial setup and on updates. To start the bot, just run `npm run start`. To stop, press `CTRL+C`.