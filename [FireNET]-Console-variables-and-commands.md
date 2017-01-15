# Server variables

* `sv_ip = 127.0.0.1` - Set server ip address (**WARNING** : YOU NEED UPDATE YOU SSL KEY FOR THIS OPERATION)
* `sv_port = 3322` - Set server port 
* `sv_root_user = administrator` - Set administator login for remote administration
* `sv_root_password = qwerty` - Set password for remote administration
* `sv_log_level = 2` - Set log level (1 - info, warnings and errors; 2 - debug)
* `sv_max_players = 1` - Set maximum player connections to master server
* `sv_max_servers = 1` - Set maximum game servers connections to master server
* `sv_thread_count = 1` - Set maximun thread count (Physical CPU count)

# Remote server variables

* `remote_server_port = 64000` - Set remote server port 

# Server work mode

* `db_mode = Redis` - Set database for server using (Redis, MySql, Redis+MySql)
* `auth_mode = Default` - Set authorization mode (Default, HTTP)

# Redis settings

* `redis_ip = 127.0.0.1` - Redis server ip adress
* `dredis_bg_saving = false` - Enable/disable Redis background saving (Automatic enabled when you use Redis+MySql)

# MySql settings
* `mysql_host = 127.0.0.1` - MySql server ip adress
* `mysql_port = 3306` - MySql port
* `mysql_db_name = FireNET` - MySql database name
* `mysql_username = admin` - MySql username 
* `mysql_password = password` - MySql password

# HTTP settings (only for auth_mode=HTTP)

* `http_login_page = http://127.0.0.1/login.php` - Set authorization PHP script location
* `http_register_page = http://127.0.0.1/reg.php` - Set registration PHP script location

# Network settings

* `bUseGlobalChat = false` - Enable/Disable global chat
* `bUsePacketDebug = false` - Enable/Disable packet debugging

# Server commands for remote server administration
* `status` - Get full server status
* `send_global_message "Hello, players!!!"` - Send message to all connected players
* `send_console_command "r_displayinfo 1"` - Send console command to all connected players
* `players` - Get players list
* `servers` - Get game server list