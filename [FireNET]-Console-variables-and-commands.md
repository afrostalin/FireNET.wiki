# Server variables
* `sv_ip = 127.0.0.1` - Main server ip address (**WARNING** : Yon need update ssl keys for updating this variabe)
* `sv_port = 3322` - Main server port 
* `sv_file_log_level = 1` - Log level for control debugging messages in log file [0-1]
* `sv_ui_log_level = 2` - Log level for control debugging messages in UI [0-2]
* `sv_thread_count = 1` - Main server thread count for thread pooling
* `sv_max_players = 1000` - Maximum players count for connection
* `sv_max_servers = 10` - Maximum game servers count for connection

# Remote server variables
* `remote_root_user = administrator` - Remote admin login
* `remote_root_password = qwerty` - Remote admin password
* `remote_server_port = 64000` - Remote server port

# Server work mode
* `db_mode = Redis` - Database mode [Redis, MySql, Redis+MySql]
* `auth_mode = Default` - Authorization mode [Default, HTTP]
* `stress_mode = false` - Changes server settings to work with stress test

# Redis settings
* `redis_ip = 127.0.0.1` - Redis database ip adress
* `redis_port = 6379` - Redis database port
* `redis_bg_saving = false` - Use redis background saving (Automatic enabled when you use Redis+MySql)

# MySql settings
* `mysql_host = 127.0.0.1` - MySql database ip address
* `mysql_port = 3306` - MySql database port
* `mysql_db_name = FireNET` - MySql database name
* `mysql_username = admin` - MySql username 
* `mysql_password = password` - MySql password

# HTTP settings (only for auth_mode=HTTP)
* `http_login_page = http://127.0.0.1/login.php` - Login page address for HTTP authorization
* `http_register_page = http://127.0.0.1/reg.php` - Register page address for HTTP authorization

# Network settings
* `net_encryption_timeout = 3` - Network timeout for new connection
* `net_magic_key = 2016207` - Network magic key for check packets for validations
* `net_max_packet_read_size = 512` - Maximum packet size for reading (bytes)
* `net_max_bad_packets_count = 10` - Maximum bad packets count from client
* `net_max_packets_speed = 4` - Maximum packets per second count by client
* `net_packet_debug = false` - Enable/Disable packet debugging

# Other settings
* `bUseGlobalChat = false` - Enable/Disable global chat

# Server commands
* `list` - Get aviable command list
* `status` - Get full server status
* `send_message ...` - Send server message to all connected players
* `send_command ...` - Send console command to all connected players
* `players` - Get players list
* `servers` - Get game server list
* `clear` - Clear UI output window
* `quit` - Full server shutdown

# Remote administration commands
* `status` - Get full server status
* `send_global_message "Hello, players!!!"` - Send message to all connected players
* `send_console_command "r_displayinfo 1"` - Send console command to all connected players
* `players` - Get players list
* `servers` - Get game server list