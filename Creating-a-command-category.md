Command categories simply group similar commands together in the help menu. As such, they allow the help menu to be more legible, especially when a lot more commands are added to the bot in the future. No one wants to comb through a bunch of irrelevant commands when they're searching for something.

***

1. First edit the comment for getCategory in the Command class. That way, others can refer to it in the future. In this example, Test will be a new category.

		/**
	 	* Returns the category of the command as an int
		* Admin = 0
		* General = 1
	 	* Test = 2
		*/
		public abstract int getCategory();
2. Create a new ArrayList<Command> in CommandManager
	
		//The following ArrayLists hold commands based on respective category
		private static ArrayList<Command> adminCommands = new ArrayList<Command>();
		private static ArrayList<Command> generalCommands = new ArrayList<Command>();
		private static ArrayList<Command> testCommands = new ArrayList<Command>();
3. Modify the switch statement in CommandManager. Use the number you assigned to the command earlier.

		switch (category) {
		case 0:
			adminCommands.add(command);
			break;
		case 1:
			generalCommands.add(command);
			break;
		case 2:
			testCommands.add(command);
			break;
		default:
			//Code
		}
4. Create a getter for the new ArrayList<Command> you made in CommandManager

		public static ArrayList<Command> getTestCmd() {
			return testCommands;
		}
5. In Help, create another ArrayList<Command> for the category

		private ArrayList<Command> adminCommands = new ArrayList<Command>();
		private ArrayList<Command> generalCommands = new ArrayList<Command>();
		private ArrayList<Command> testCommands = new ArrayList<Command>();
6. In the onGuildMessageReceived method of Help, set the ArrayList<Command> to the corresponding getter

		adminCommands = CommandManager.getAdminCmd();
		generalCommands = CommandManager.getGenCmd();
		testCommands = CommandManager.getTestCmd();
7. Create a new field in the help menu embed as so

		help.addField("Admin Commands", printMessage(adminCommands), false);
		help.addField("General Commands", printMessage(generalCommands), false);
		help.addField("Test Commands", printMessage(testCommands), false);
8. Upon running the bot and calling the help menu, you should see the new category, however, there wont be any commands inside of it. To add commands to it, change the return value of the command's getCategory method to the number of the new category you created.

		@Override
		public int getCategory() {
			return 2; //Test category
		}