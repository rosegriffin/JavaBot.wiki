Other than step 1, the steps in this guide are for Eclipse. If you are using something else, search "how to import git project in [your IDE]" and "how to change run configurations in [your IDE]." Also ensure your IDE has Maven support.

***

1. Fork the JavaBot repository.
2. On Eclipse, go to Window > Show View > Other... > Git > Git Repositories > Open
3. Click "Clone a Git repository" 
4. Under the "Location" section, paste your repository's link next to "URI"
5. Keep clicking next until you can click finish. Take note of the directory your project will be saved in.
6. Go to File > Import... > Maven > Existing Maven Projects
7. Select your project's root folder as the root directory and click finish.
8. Wait for the project to finish building. All dependencies should have been added and there should be no errors.
8. Go to Run > Run Configurations > Arguments > and paste your bot's token in the first line of "Program Arguments."
   * Again, to obtain your token, go to [Discord Developer Portal](https://discord.com/developers/docs/intro) > Applications > Select your bot > Bot > and click copy under "Token."
9. Click apply and run from the Bot class.

Once running the bot, you will get the error _"java.io.FileNotFoundException: Credentials file not found."_
If you don't plan on changing how the bot interacts with Google Sheets (CheckIn command), you may ignore this error since all it affects 
is the CheckIn command.

Otherwise, if you do wish to make changes to CheckIn, continue to the next page.