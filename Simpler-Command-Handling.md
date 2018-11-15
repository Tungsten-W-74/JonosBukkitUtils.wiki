This enforces the Command Design Pattern, making commands easier to read, understand, debug and work with instead of dumping them all in a single enormous bukkit command executor class with dozens of switch/case statements. You can also enable logging of commands by setting the boolean value in the constructor to true.

## Features
- Enforces Command Design Pattern
- Automatically parses arguments into types e.g. `int`, `Player` from their name. [List of data types and how to add them yourself](https://github.com/Jonodonozym/JonosBukkitUtils/blob/master/src/jdz/bukkitUtils/ArgumentParsers.java)
- Common tasks like enforcing permissions can be done with annotations. [List of annotations](https://github.com/Jonodonozym/JonosBukkitUtils/tree/master/src/jdz/bukkitUtils/commands/annotations)

## Usage

My [Booster plugin](https://github.com/Jonodonozym/gcBoosters/tree/master/src/jdz/gcBoosters/commands/member) is a good example which uses this.

- create a class that extends the **jdz.jbu.commands.CommandExecutor** class e.g. MyCommandExecutor
- in the constructor call `super(plugin, commandLabel);`
- register the executor in your plugin's onEnable with `new MyCommandExecutor.register(plugin);`
- Implement the `getSubCommands()` method to return all sub-commands

Example sub-command:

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