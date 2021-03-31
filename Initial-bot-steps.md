If you're here, you're looking to set up a Discord bot (probably for a self-host of Cherry or another bot). If so, this might help!

# Creating the bot application
- Log into the [Discord Developer Portal](https://discordapp.com/developers/applications/me).
- Click the "New Application" button (it should be in the top-right corner of your screen). You'll see a prompt asking for your bot's name.
- Enter your bot's name and click the "Create" button.

# Creating the bot user account
At this point, you should be in the "General Information" tab. You should see the "Application ID" here, take note of that. You'll need it later to invite your bot to your server. If you'd like, you can also change the profile picture and name of your application here.

- Click the "Bot" tab.
- Click the "Add Bot" button. You'll see a prompt asking if you would like to add a bot.
- Click the "Yes, do it!" button.

You should now see your bot's tag and a few toggles/switches.

- Click the "Public Bot" toggle to disable it.
- Click the "Save Changes" button that pops up. This ensures that **only you** can invite your bot to servers.

**NOTE:** You'll also see the bot token under the "Token" heading on this tab. You'll need to use this token in your `.env` file (assuming you're doing a self-host of Cherry here).

# Invite your bot
The invite link looks like: `https://discord.com/api/oauth2/authorize?client_id=YOUR_APPLICATION_ID_HERE&permissions=8&scope=bot`
- Replace the `YOUR_APPLICATION_ID_HERE` part with your application ID from earlier.
- Copy and paste your invite link into any browser and follow the given process.
- Check your server to confirm that your new bot is in it.

**NOTE:** The `permissions=8` part is what creates a bot role with administrator permissions upon invite. You may manually adjust permissions within your server whenever you want.

Congratulations! You have successfully created and invited your bot!