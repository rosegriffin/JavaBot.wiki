Other than step 1, the steps in this guide are for Eclipse. If you are using something else, search "how to import git project in [your IDE]" and "how to change run configurations in [your IDE]." Also ensure your IDE has Maven support.

***

1. Fork the JavaBot repository.
2. On Eclipse, go to File > Git > Projects from Git > Next
3. Click "Clone URI."
4. Under the "Location" section, paste your repository's link next to "URI."
5. Keep clicking next until you can click finish.
6. You should now see the JavaBot project in your Package Explorer.
7. At this point, you may get errors since the dependencies have not been added to the project yet. The dependencies should be added once the project is finished building. 
    * If not, verify you have the m2e plugin. (Help > Install new Software... > what is already installed? > look for m2e) You can also download [JDA](https://ci.dv8tion.net/job/JDA/) and manually add it to the project build path, however I would not recommend this.
8. Go to Run > Run Configurations > Arguments > and paste your bot's token in the first line of "Program Arguments."
   * Again, to obtain your token, go to [Discord Developer Portal](https://discord.com/developers/docs/intro) > Applications > Select your bot > Bot > and click copy under "Token."
9. Click apply and run from the Bot class.

Once running the bot, you will get the error _"java.io.FileNotFoundException: Credentials file not found."_
If you don't plan on changing how the bot interacts with Google Sheets (CheckIn command), you may ignore this error since all it affects 
is the CheckIn command.

Otherwise, if you do wish to make changes to CheckIn, continue to the next page.