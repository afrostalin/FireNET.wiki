# Server variables (sets in `server.cfg`)

* `sv_ip = 127.0.0.1` - Set server ip address (**WARNING** : YOU NEED UPDATE YOU SSL KEY FOR THIS OPERATION)
* `sv_port = 3322` - Set server port 
* `sv_admin = admin` - Set administator login for remote administration
* `sv_adminPassword = qwerty` - Set password for remote administration
* `sv_loglevel = 2` - Set log level (1 - info, warnings and errors; 2 - all)
* `sv_maxplayers = 1000` - Set maximum player connections to master server
* `sv_maxservers = 100` - Set maximum game servers connections to master server
* `sv_maxthreads = 4` - Set maximun thread count (Physical CPU count)

# Server work mode

* `db_mode = Redis` - Set database for server using (Redis, MySql, Redis+MySql)
* `auth_mode = Default` - Set authorization mode (Default, HTTP)

# Redis settings

* `db_redis_host = 127.0.0.1` - Redis server ip adress
* `db_redis_background_saving = 0` - Enable/disable Redis background saving (Automatic enabled when you use Redis+MySql)

# MySql settings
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

# HTTP settings (only for auth_mode=HTTP)

* `http_auth_page = http://firenet.netai.net/auth.php` - Set authorization PHP script location
* `http_reg_page = http://firenet.netai.net/reg.php` - Set registration PHP script location

# Network settings

* `net_global_chat_enable = 0` - Enable/Disable global chat

# Server commands for remote server administration
* `status` - Get full server status
* `send_global_message "Hello, players!!!"` - Send message to all connected players
* `send_console_command "r_displayinfo 1"` - Send console command to all connected players
* `players` - Get players list
* `servers` - Get game server list
* `restart` - Restart server
* `quit` - Shutdown server

