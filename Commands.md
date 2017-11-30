# CommandExecutor & SubCommands

This enforces the Command design pattern, making commands easier to read, understand, debug and work with instead of dumping them all in a single enormous bukkit command executor class with dozens of switch/case statements. You can also enable logging of commands by setting the boolean value in the constructor to true.
 
## Usage
- create a class that extends the **jdz.jbu.commands.CommandExecutor** class e.g. MyCommandExecutor
- You don't have to do plugin.getCommand().setExecutor; that's done for you.
- Now back in your MyCommandExecutor, there are 2 methods you need to implement. The first returns the default sub-command and is automatically executed when the player does /myCommand. The next is a list of sub-commands that you will define yourself.
- To add sub-commands e.g. /myCommand cd, create a new class extending the **SubCommand** class like so and add it to the sub-commands list in the executor

Example class:

	@CommandLabel("warp") // REQUIRED
	@CommandRequiredArgs(0) // if 0, can leave out
	@CommandUsage("/plot warp") // displayed if given insufficient arguments or execute returns false, optional
	@CommandPermission("myPlugin.plot.warp") // permission required to execute the command, optional
	public class PlotWarpCommand extends SubCommand{
		@Override
		public void execute(CommandSender sender, Set<String> flags, String... args) {
			// do your magic here
		}
	}

- You can also add the @CommandExecutorPlayerOnly annotation to your command executor
- flags can be entered anywhere in the command and is denoted in-game by -{flag}