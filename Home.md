### Welcome to the BungeeQueue wiki!

## Using Spigot plugins to sudo or force the player into the queue
In order to do this you need a specialized CommandSender Plugin in order to send commands from a spigot server into bungeecord here is a free resource that can do that for your

https://www.spigotmc.org/resources/commandbrothers-%C2%BB-send-console-commands-from-bukkit-to-bungeecord.44901/

All you need to do then is force the player to run /bungeeplayer move (server name) and they will enter the queue for that server.

PLEASE make sure that you READ THE DOCUMENTATION for the plugin listed above, it must be installed in a specific manner, and on ANY server you wish to send the commands from or too

## If you are a developer
If you want to add features/cutsomization to bungeequeue you can download the entire source folder on this github page, or simply add the bungeequeue.jar into your library and you can add players too the queue using the initiateMove method has 2 requirements to run, a ProxiedPlayer player object of the player you want to be queued, and a String serverTarget which is the name of the server you want them to be moved too.


