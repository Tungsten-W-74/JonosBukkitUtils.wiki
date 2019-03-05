# Jono's Bukkit Utils Wiki

Welcome to the wiki for JBU. This contains most of the features available in this plugin.

# Maven Installation
First, obtain the .jar for JBU, then run the command:
mvn install:install-file -Dfile=**{PATH TO JBU JAR}** -Dpackaging=jar -DgroupId=jdz.bukkitUtils -DartifactId=JonosBukkitUtils -Dversion=**{INSERT DESIRED VERSION HERE}**

Then to use JBU in any maven project, just add the following dependency: 
```
<dependency>
	<groupId>jdz.bukkitUtils</groupId>
	<artifactId>JonosBukkitUtils</artifactId>
	<version>{$JBU.version}</version>
	<scope>provided</scope>
</dependency>
```

To update JBU, you will need to manually re-compile or download the JBU .jar, then install again.