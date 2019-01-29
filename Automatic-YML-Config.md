Every single time you use a config.yml file, you always need to write code to load data into a java format, and sometimes more code to save back to the yml file. This is an incredibly tiresome process, which is why I've made an AutoConfig class for you to use.

## Features
- Auto-generates .yml saving and loading methods
- Generates new .yml files and sets default values on the fly
- Reloads config dynamically whenever the ConfigReloadEvent is called
- @NotConfig to ignore fields
- works with static fields - removes excess code from singleton pattern

## Example

```
public class MyConfig extends AutoConfig {
  @Getter @Setter private static int A = 5;
  @Getter @Setter private static String B = "Test";
  @Getter @Setter @NotConfig private static int C = 10;
}
```
(Getter and Setter annotations are from Lombok)

then in your plugin's `onEnable`, you can do:
```
new MyConfig().registerEvents(plugin);
```

and you're done! If you don't want to use the ConfigReloadEvent, instead manually save and load, then:
```
var config = new MyConfig();
config.reloadConfig();
config.setA(10);
config.saveChanges();
```

Either way generates the following YML file:
```
A: 5
B: test
```

note that `C` was skipped due to the @NotConfig Annotation
