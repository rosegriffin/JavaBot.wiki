Following the steps below will allow your bot to interact with Google Sheets. Again, make sure that you have the right dependencies installed, which include the Google API client, Google OAuth client, and the Google Sheets API. These should have already been added to the project for you upon initially building the project.

It is assumed that you have already set up your own server for testing, created a member role, and enabled Discord developer mode. Your bot's role must be above the member role in order for people on the server to be assigned it.

Again, do you not have to set this up if you don't plan on changing how the bot interacts with google sheets.

***

First, you must obtain OAuth credentials in order to access Google Sheets through the bot. Do not upload it and the tokens folder to Github.

### Obtaining OAuth Credentials
1. Go to the [Google Cloud Console.](https://console.cloud.google.com/getting-started)
2. Click Select a project.
3. Click "New Project" and name it.
4. Go to APIs & Services, select your project, and click "Enable APIs and services"
5. Type in "Sheets" and enable Google Sheets API
4. click Credentials > Configure Consent Screen
5. When prompted for user type, select external.
6. In the first page, you may only fill out the required information.
7. You can skip the scopes page.
8. Add yourself as a test user.
9. Scroll down and click "back to the dashboard."
10. Go to Credentials > Create Credentials > OAuth Client ID
11. Select Desktop app and click create.
12. Download the credentials you have created. It should be a JSON file named "client_secret..."
13. Rename it to "credentials."
14. Create a folder named "resources" in the src package of the JavaBot project and move your credentials.JSON there.
15. Refresh your IDE and make sure credentials.JSON is visible in the package explorer.
16. Run the bot. You will then be prompted in a new tab to log in to a Google account. Log in with the account you added as a test user.

A new folder named "tokens" with a file named "StoredCredential" has now been created. You will no longer need to authenticate every time you run the bot. Delete this when you change the sheets scopes.

When you attempt to use the CheckIn command at this point, you will get the message "Unable to get values from spreadsheet." This is because you haven't designated a spreadsheet to read from yet.

### Reading from a spreadsheet
1. Create a new spreadsheet. You may link it to a Google Form if you want. It should at least have a column dedicated to name and another to Discord Tag.
    * For example, here is my spreadsheet. Test is a user not in the server, while Rose is.
    
        |   | A | B |
        | --- | --- | --- |
        | 1 | Name | Discord Tag |
        | 2 | Test | test#0123 |
        | 3 | Rose | rose#1111 |
2. Copy the spreadsheet ID and paste it into the spreadsheetId string in CheckIn.java
    * The spreadsheet ID is the long string of characters in your spreadsheet's link
3. Copy and paste the id of your server's member role into the roleID long in Checkin.java
4. In range, type in the range of the cells you would like to read from. In the example I provided above, I would use "A2:B" If you change the order of the columns you must change which indexes of row you would get from.
5. Run the bot and try using the CheckIn command. You shouldn't get any errors, other than "unable to add [Discord tag]"

If you use the CheckIn command and see "unable to add [Discord tag]" in the console while the person with that tag is in the server and doesn't have the member role, they have not been cached yet. In order for them to be cached, they must join the server while the bot is running or join a voice channel. 