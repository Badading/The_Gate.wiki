# Quick Setup
Requierments:

* Low latency MYSQL-Server
* [Bungeecord setup](https://www.spigotmc.org/wiki/bungeecord/)
* The Plugin has to be on every spigot/paper server


If you just want to try out the new Bungee-mode you have to change the following settings in the `config.yml` file:

 PluginSettings:

  `Savefile: MYSQL`                    requierd save format

  `Username: user`                     login information of your MYSQL database
  
  `Password: 12345`                    login information of your MYSQL database
  
  `Path: //web-adress/database_name`     web-address of your MYSQL server  
                                        if you have trouble with your SSL certificate and want to disable it append`?SSL=false`

  `AutoSyncDatabase: 6000`              intervall on wich the server syncronises with the database (-1 to disable it)
                                        alternatively you can use the `SyncDB`-command
  
 BungeeSettings:

  `UseBungee: TRUE`                       enables the bungee mode

  `ServerName: test`                      the server name defined in the bungeecord´s config.yml in servers

The plugin will create the requierd database tables
