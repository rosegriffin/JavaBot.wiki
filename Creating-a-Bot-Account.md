First, you must create your own bot account for testing. A bot account is a type of user account on Discord that is used for automating tasks. They are authenticated through tokens, which essentially, you can use to control the bot account. As such, never share your bot's token with someone else.

***

[Visual Guide](https://discordpy.readthedocs.io/en/stable/discord.html)
(If you decide to follow this guide, please read steps 7 and 10 on this wiki since some of the bot's settings are different.)

Create a bot account:
1. If you haven't already, create a new server where you can invite and test the bot.
2. Log in to the [Discord Developer Portal.](https://discord.com/developers/docs/intro)
3. Click "Applications" on the top left.
4. Click "New Application" and name it whatever you wish.
5. Click "Bot" under "Settings" and select "Add Bot."
6. Ensure that "Public Bot" Is checked. That way, your bot can be added to the club testing server where other members can check out new features you've added.
7. If you plan on making changes to how the bot interacts with Google Sheets (CheckIn command) Scroll down to "Privileged Gateway Intents" and check "Server Members Intent." This allows to bot to cache members that join the server and assign them the member role.

Now, add the bot account to a server:

8. Click "OAuth2" under "Settings."
9. Select "Bot" under "Scopes."
10. Under permissions, select the following. Feel free to add new permissions:
    * Manage Roles
    * Manage Nicknames
    * View Channels
    * Send Messages
    * Manage Messages
    * Embed Links
    * Attach Files
    * Read Message History
11. Copy the URL above, under scopes, and paste it in your browser. You should now be able to add the bot to your server.
12. Make note of your bot's token (Under "Token" in the "Bot" section) as you will need it later.
