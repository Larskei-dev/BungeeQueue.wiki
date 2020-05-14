### Welcome to the BungeeQueue wiki!

## Using Spigot plugins to sudo or force the player into the queue
In order to do this you need a specialized CommandSender Plugin in order to send commands from a spigot server into bungeecord here is a free resource that can do that for your

https://www.spigotmc.org/resources/commandbrothers-%C2%BB-send-console-commands-from-bukkit-to-bungeecord.44901/

All you need to do then is force the player to run /bungeeplayer move (server name) and they will enter the queue for that server.

PLEASE make sure that you READ THE DOCUMENTATION for the plugin listed above, it must be installed in a specific manner, and on ANY server you wish to send the commands from or too

## If you are a developer
If you want to add features/cutsomization to bungeequeue you can download the entire source folder on this github page, or simply add the bungeequeue.jar into your library and you can add players too the queue using the initiateMove method has 2 requirements to run, a ProxiedPlayer player object of the player you want to be queued, and a String serverTarget which is the name of the server you want them to be moved too.


### Terms of Service
While you are welcome to download and modify BungeeQueue as much as you want, I do have stipulations to it.

1) Modified versions of bungeequeue cannot be posted on spigot, MC-Market, BlackSpigot, or other major .jar providing websites, as your own or as me listed as an author without specific personal approval.
2) You may not remove my author markings inside of bungeequeue, such as inside of the main class, and in the plugin.yml
3) If you modify the plugin you will not be given support for it, I do not want to deal with your code or modifications to this plugin.
4) You cannot sell your fork or a copy of bungeequeue for any form of money or monetary currency
5) You may not rebrand BungeeQueue and claim it as your own (That is basically plagiarism)
6) You may not use BungeeQueue source code in a malicious manner (Such as making the regular queue multiplier 2,000,000 and the donor multiplier 1 in order to increase donations, just have common sense, and be ethical to your players; or to use as a library/source reference for a paid resource, bungeequeue is free, and it will remain that way)

If you are found breaking these Terms you will be reported on the applicable platforms for TOS violations of my own, and of the companies listed: Discord, Telegram, SpigotMC and MC-Market, and your account will be removed from their website, as well as being permanently blocked from any and all of my resources and support.

