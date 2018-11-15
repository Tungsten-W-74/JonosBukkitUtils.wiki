# CommandExecutor & SubCommands

This enforces the Command design pattern, making commands easier to read, understand, debug and work with instead of dumping them all in a single enormous bukkit command executor class with dozens of switch/case statements. You can also enable logging of commands by setting the boolean value in the constructor to true.
 
## Usage
- create a class that extends the **jdz.jbu.commands.CommandExecutor** class e.g. MyCommandExecutor
- You don't have to do plugin.getCommand().setExecutor; that's done for you.
- Now back in your MyCommandExecutor, there are 2 methods you need to implement. The first returns the default sub-command and is automatically executed when the player does /myCommand. The next is a list of sub-commands that you will define yourself.
- To add sub-commands e.g. /myCommand cd, create a new class extending the **SubCommand** class like so and add it to the sub-commands list in the executor

Example class:

```
@CommandLabel("warp") // REQUIRED
@CommandUsage("/plot warp [target]") // displayed if given insufficient arguments, optional
@CommandPermission("myPlugin.plot.warp")
public class PlotWarpCommand extends SubCommand {

	@CommandMethod
	public void warpToOwn(Player sender) {
		warpToTarget(sender, sender);
	}

	@CommandMethod
	public void warpToTarget(CommandSender sender, OfflinePlayer target) {
		// do your magic here
	}
}
```

In this example, players can use `/plot warp` to warp to their own plot, or `/plot warp [playername]` to warp to a specific player's plot.

There are lots of other annotations you can use for things like command executor permissions. Check out the [repo folder](https://github.com/Jonodonozym/JonosBukkitUtils/tree/master/src/jdz/bukkitUtils/commands/annotations) for more details