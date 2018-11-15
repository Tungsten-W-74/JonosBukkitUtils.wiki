Want to use dynamic SQL databases, protecting your plugin's data from server crashes, but don't want to learn SQL syntax? If you can decipher the Object relational mapping stuff (ORM), then you're in luck. Otherwise, too bad! However, this api still simplifies the JDBC driver a lot, making your life easier.

### Example usage
To create your database, simply extends the SqlDatabase class

- [Example 1 - Basic Usage](https://github.com/Jonodonozym/gcBoosters/blob/master/src/jdz/gcBoosters/data/BoosterDatabase.java)
- [Example 2 - Beta ORM Database](https://github.com/Jonodonozym/UnlimitedEconomy/blob/master/src/jdz/UEconomy/data/UEcoDatabaseSQL.java), [ORM data class](https://github.com/Jonodonozym/UnlimitedEconomy/blob/master/src/jdz/UEconomy/data/UEcoEntry.java)
- [Example 3 - Beta ORM Database](https://github.com/Jonodonozym/JonosBukkitUtils/blob/master/src/jdz/bukkitUtils/messengers/OfflineMessengerSQL.java), [ORM data class](https://github.com/Jonodonozym/JonosBukkitUtils/blob/master/src/jdz/bukkitUtils/messengers/Message.java)

### Features
- Automatically generates an sqlConfig.yml file the first time you run your plugin
- Auto-reconnects if the connection temporarily drops
- Basic ORM model
- methods to query, update or update asynchronously