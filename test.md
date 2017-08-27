# Dependencies #
Scorched Moon server requires python3, it is not backwards compatible with python 2.

# Launching Scorched Moon server #
Scorched Moon server is designed to run as a standalone application independent of any clients. Simply running scorched_moon_server.py will start the server directly. Once started the server is non-interactive and can only be controlled by logging in remotely with a client or telnet.

# Scorched Moon server arguments #
Scorched Moon accepts the following arguments on launch

## Argument List ##
  * --log or -l - followed by a number (example -l 3) sets the level of logging. 1 is the highest most complete information while 4 (default) provides only errors
  * --debug or -d - enables debug mode, debug mode overrides logging settings to level 1 regardless of other settings
  * --help or -h - Shows a list of arguments
  * --create or -c - Creates a new settings.conf file with default settings

