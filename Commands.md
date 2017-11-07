# CommandExecutor & SubCommands

This enforces the Command design pattern, making commands easier to read, understand, debug and work with instead of dumping them all in a single enormous bukkit command executor class with dozens of switch/case statements. You can also enable logging of commands by setting the boolean value in the constructor to true.
 
## Usage
- create a class that extends the *jdz.jbu.commands.CommandExecutor* class e.g. MyCommandExecutor
- You don't have to do plugin.getCommand().setExecutor; that's done for you.
- Now back in your MyCommandExecutor, there are 2 methods you need to implement. The first returns the default sub-command and is automatically executed when the player does /myCommand. The next is a list of sub-commands that you will define yourself.
- To add sub-commands e.g. /myCommand cd, create a new class extending the *SubCommand* class like so and add it to the sub-commands list in the executor

Example class:
	@CommandLabel("cd")
	@CommandRequiredArgs(0) // if 0, can leave out
	@CommandUsage("/myCommand cd") // optional; only gets displayed if the user uses insufficient arguments or execute returns false
	@CommandPermission("myPlugin.myCommand.cd") // permission required to execute the command, optional
	public class CommandC extends SubCommand{
		@Override
		public boolean execute(CommandSender sender, String... args) {
			// do your magic here
			return true; // if command was used correctly
		}
	}

- You can also add the @CommandExecutorPlayerOnly annotation to your command executor