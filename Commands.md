Commands:

`<argument> <- Required argument`

`[argument] <- Optional argument`


**`/gatetools`**

Will open the gate tools UI.

All other commands are available under the root command /thegate.

**`/thegate help`**

Will show a list of commands available to you.

**`/thegate reload`**

Will reload the config of the plugin.

**`/thegate permission info [admin|owner|user]`**

Will show you the list of permissions in that group.

**`/thegate syncdb`**

Will synchronize the plugin with the database.

**`/thegate gatedescription <address> <description>`**

Will set the description for a gate with the given address.
(the description can be seen above the gate in the hologram or in the item description in the quick dial UI or the Abydos Cartouch)

**`/thegate gatename <address> <name>`**

Will set the name for a gate with the given address.
(the name can be seen above the gate in the hologram or in the item description in the quick dial UI or the Abydos Cartouch)

**`/thegate create <address> [angle] or in the console /thegate create <address> <worldname> <x> <y> <z> <angle>`**

Will create a gate where the player is standing or from the console at the given loation.

**`/thegate rotate <address> <angle>`**

Will set the rotation of the gate with the given address.

**`/thegate rotatenear <angle>`**

Will rotate the gate closest to the players location.

**`/thegate commands list <address>`**

Will show a list of all the commands that are registerd on a gate with the given address.<br>
All the commands are clickable and will be executed by the player when clicked.<br>
Using the `[X]` at the end of the command will remove it form the gate.<br>

**`/thegate commands add <address> <player|console> <OnEnter|OnExit|OnActivate|OnDeactivate> <command>`**

Will add a given command to the gate.<br>
The command is triggered by the gate for the given event.<br>
Possible place holders:<br>
-`{PLAYER}` gets the name of the player who triggered the event<br>
-`~ or ~ ~ or ~ ~ ~` for relative position to the player, can be used with coordinates(~ ~10 ~)<br>

**`/thegate commands remove <address> <OnEnter|OnExit|OnActivate|OnDeactivate> <index>`**

It is adviced to use the `/thegate commands list <address>` command to remove commands form a gate