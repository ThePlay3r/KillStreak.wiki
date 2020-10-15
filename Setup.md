# Plugin Setup

###### Be sure to have PLJRApi already setted up on your server.
----
### Main setup
**1.** Put the latest `KillStreak.jar` into your `plugins/` folder. <br>
**2.** Restart the server. <br>
**3.** You're done!

----
### MySQL Setup
The plugin will automatically use PLJRApi DataSource, but if you for some reason want to use another database, here is how. <br>
However, the data **won't be transfered**, you will have to do that all by yourself.

**1.** Fill the required login details at `mysql` in `KillStreak/config.yml`. <br>
**2.** Set `mysql.enabled` to `true` in `KillStreak/config.yml`. <br>
**3.** Restart the server. <br>
**4.** You're done!