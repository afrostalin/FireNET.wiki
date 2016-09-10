# Server variables (sets in `server.cfg`)

* `sv_ip = 127.0.0.1` - set server ip address (**WARNING** : YOU NEED UPDATE YOU SSL KEY FOR THIS OPERATION)
* `sv_port = 3322` - set server port 
* `sv_admin = admin` - set administator login for remote administration
* `sv_adminPassword = qwerty` - set password for remote administration
* `sv_debuglevel = 0` - set debug level (0 - no debug, 1 - debug)
* `sv_loglevel = 0` - set log level (0 - only main info and errors, 1 - main info, warnings, errors, 3 - all info)
* `sv_maxplayers = 1000` - set maximum player connections to master server
* `sv_maxservers = 100` - set maximum game servers connections to master server
* `sv_maxthreads = 4` - set maximun thread count (Physical CPU count)

# Server commands (can use in server input panel or remote admin panel)
* `status` - get full server status
* `send_global_message "Hello, players!!!"` - send message to all connected players
* `send_console_command "r_displayinfo 1"` - send console command to all connected players
* `players` - get players list
* `servers` - get game server list
* `restart` - restart server
* `quit` - shutdown server

