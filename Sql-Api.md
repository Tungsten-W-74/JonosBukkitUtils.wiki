# Sql Api

Want to use dynamic SQL databases, protecting your plugin's data from server crashes, but don't want to learn SQL syntax? well too bad! To use this api, you still need to write your own SQL statements as Strings. However, this api simplifies the JDBC driver a lot, making your life easier.

This library offers the following features: 
- Automatically generates an sqlConfig.yml file the first time you run your plugin
- **new SqlApi(plugin)**, connect to an SQL database using said config file.
- Auto-reconnects if the connection temporarily drops
- **getRows(String query)**, fetches rows as a List<String[]>, where a String[] is a single row.
- **executeUpdate(String update)**, execute updates such as insertions using ;
- **getColumns(String tableName)**
- **hasTable(String tableName)**
- **addTable(String tableName, SqlColumn[] columns)**
- **removeTable(String tableName)**, also known as dropping tables
- adding and removing multiple columns at once
- An example **SqlMessageQueue**, which uses the **SqlApi** to store and send messages to offline players when they come online.