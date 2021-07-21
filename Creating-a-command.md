After you have successfully set up the project in your IDE, it's time to create a command! Read the [JDA javadocs](https://ci.dv8tion.net/job/JDA/javadoc/index.html) for more information on how to implement certain features.

***
### Writing a command with no arguments
1. Create a new class in the BotCommand package. Name it the name of your command.
2. Extend Command and import inherited methods. Make sure you've imported everything else as well.
		
		public class Test extends Command {
			
			@Override
			public void onGuildMessageReceived(GuildMessageReceivedEvent event, String[] args) {
				//Empty for now
			}

			//Other imported methods
		}
3. Finish writing the getters

		@Override
		public String getName() {
			return "Test";
		}

		@Override
		public int getCategory() {
			return 1; //General category
		}

		@Override
		public String getDescription() {
			return "This is a test command";
		}

		@Override
		public String getExample() {
			return getDescription() + "\nExample: " + Bot.PREFIX + "" + getName();
		}
4. Write what you want to be executed when the command is used in the onGuildMessageReceived(...) method. In this example, the bot will just say "Hello!"
	
		@Override
		public void onGuildMessageReceived(GuildMessageReceivedEvent event, String[] args) {
			event.getChannel().sendMessage("Hello!").queue();
		}
    * **How does this work?** onGuildMessageReceived is an event provided by JDA. As its name implies, it is the event when a new message is received in a server. When a new message is sent, the onGuildMessageReceived override in CommandManager is executed. First, it gets the contents of the message and checks to see if the message is a command by seeing if it starts out with the box prefix. If yes, it continues and calls the onGuildMessageReceived method for the appropriate command. 
5. Go to the constructor of CommandManager, and pass in your command to addCommand(...)

		public CommandManager() {
			addCommand(new Help());
			addCommand(new Meet());
			addCommand(new Clear());
			addCommand(new CheckIn());
			addCommand(new Test()); //New command
		}
6. Test your new command. You should now be able to see it in the help menu and call it. In this example, test can be called through "!Test" or "!test"

### Writing a command with arguments

1. To add arguments to your command, first create a new String[] variable to hold them.

		private String[] args = {"word"};
2. Override getArgs() from Command
	
		@Override
		public String[] getArgs() {
			return args;
		}
3. You can access arguments from the String[] variable args passed in onGuildMessageReceived. In this example, the test command just repeats the argument back. If a user sends "!test hello" the bot will send "hello" back.

		@Override
		public void onGuildMessageReceived(GuildMessageReceivedEvent event, String[] args) {
			String word = args[1];
			event.getChannel().sendMessage(word).queue();
		}
    * The first argument in the array is at the index 1 since index 0 holds the name of the command.
4. To add another argument, simply add another entry to the args array.

		private String[] args = {"word", "times"};
5. Do something with that new argument. In this example, the bot repeats the word as many times as the user specifies. So "!test hello 2" will make the bot send "hello" 2 times.

		@Override
		public void onGuildMessageReceived(GuildMessageReceivedEvent event, String[] args) {
			String word = args[1];
			int times = Integer.parseInt(args[2]); //Convert string to int
			
			for (int i = 0; i < times; i++) {
				event.getChannel().sendMessage(word).queue();
			}
		}