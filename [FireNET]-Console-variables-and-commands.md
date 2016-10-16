# Server variables (sets in `server.cfg`)

* `sv_ip = 127.0.0.1` - set server ip address (**WARNING** : YOU NEED UPDATE YOU SSL KEY FOR THIS OPERATION)
* `sv_port = 3322` - set server port 
* `sv_admin = admin` - set administator login for remote administration
* `sv_adminPassword = qwerty` - set password for remote administration
* `sv_loglevel = 0` - set log level (0 - only main info and errors, 1 - main info, warnings, errors, 2 - all info)
* `sv_maxplayers = 1000` - set maximum player connections to master server
* `sv_maxservers = 100` - set maximum game servers connections to master server
* `sv_maxthreads = 4` - set maximun thread count (Physical CPU count)

* `db_mode = Redis` - set database for server using (Redis, MySql, Redis+MySql)

* `db_redis_host = 127.0.0.1` - Redis server ip adress
* `db_redis_background_saving = 0` - Enable/Disable Redis background saving (Automatic enabled when you use Redis+MySql)

* `db_mysql_host = 127.0.0.1` - MySql server ip adress
* `db_mysql_port = 3306` - MySql port
* `db_mysql_database = database_name` - MySql database name
* `db_mysql_username = username` - MySql username 
* `db_mysql_password = password` - MySql password

* `db_mysql_auth_table_name = users` - Set MySql table name for authorization
* `db_mysql_auth_uid_element_name = uid` - Set name for uid element in table
* `db_mysql_auth_login_element_name = login` - Set name for login element in table
* `db_mysql_auth_password_element_name = password` - Set name for password element in table
* `db_mysql_auth_ban_status_element_name = ban` - Set name for ban element in table

* `net_global_chat_enable = 0` - Enable/Disable global chat

# Server commands (can use in server input panel or remote admin panel)
* `status` - get full server status
* `send_global_message "Hello, players!!!"` - send message to all connected players
* `send_console_command "r_displayinfo 1"` - send console command to all connected players
* `players` - get players list
* `servers` - get game server list
* `restart` - restart server
* `quit` - shutdown server

