# Node.js
- Retrieve the installation script for Node v14 with the following:
```shell-session
$ cd ~
$ curl -sL https://deb.nodesource.com/setup_14.x -o nodesource_setup.sh
```

- Install Node with:
```shell-session
$ sudo bash nodesource_setup.sh
$ sudo apt install nodejs
```

- Verify the installation with:
```shell-session
$ node -v

(Output)
v14.16.0
```

# Getting Cherry
- Navigate to the folder location where you like to keep the bot files
- Clone the repository using `git clone https://github.com/Chiitoi/Cherry.git Cherry`
  - The `Cherry` at the end is just the name of the folder for the bot files. You may use any name here; if no name is provided, `Cherry` will be used as the name.

# Bot Settings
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
- Open Command Prompt
- Navigate to the folder location where you like to keep the bot files
- Run the following commands:
```shell-session
npm install # Installs required dependencies
npm run build # Compiles bot code
npm run start # Starts bot
```

You should see a message saying your bot is online!

# IMPORTANT THINGS TO NOTE
- It is up to you to maintain the `.env` file. If any categories or other channels, it is your responsibility to reflect those changes in the `.env` file. To edit, follow the same process in the "Bot Settings" section; however, type `nano .env` instead to edit the file.
- If any bot settings are incorrect, you will be notified and the bot will shut down
- To update the bot, navigate to your bot folder and run the following commands:
```shell-session
git pull # Fetches updates
npm run build # Compiles bot code
```
- You only have to run `npm run build` upon initial setup and on updates. To start the bot, just run `npm run start`. To stop, press `CTRL+C`.
