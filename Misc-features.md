# Misc features
*aka I can't be arsed making any more pages*

## Vault Loader
Requires Vault to use this feature

**VaultLoader.getEcnomoy()**, **getChat()** and **getPermissions()**, which will return null if you don't have anything set up. Just cuts out a couple of lines of code, really.
 
## Schematics loader for WorldEdit
Requires WorldEdit to use this feature

loads schematics found in your plugin's directory or sub-directories with **new Schematics(plugin)**, then fetch them as a **CuboidClipboard** using **schematics.get(fileName)**. Note: doesn't need the path, just the file name e.g. "house.schematic".
 
## Plugin updater
Shamelessly stolen from https://bukkit.org/threads/updater-2-3-easy-safe-and-policy-compliant-auto-updating-for-your-plugins-new.96681/page-8#post-2158575.

Lets you automatically auto-update your plugin from the releases you post on devbukkit. (to-do, also github)
 
Usage: **PluginUpdater updater = new PluginUpdater (plugin, bukkitID, plugin.getFile(), Updater.UpdateType.DEFAULT, false)**