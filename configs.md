# Configs
## General
Config Option | Value Type | Description
--- | :---: | :------:
AP_DISABLE | Bool | Disables the Addon

## Remote Admin Permissions
Config Option | Value Type | Description
--- | :---: | :------:
AP_RM_* | List | Gives a user or usergroup access to all remote admins features (excluding commands)
### Player Info
Config Option | Value Type | Description
--- | :---: | :------:
AP_RM_PLAYER_INFO_REQUEST | List | Gives a user or usergroup access to request a players information
AP_RM_PLAYER_INFO_REQUEST_IP | List | Gives a user or usergroup access to request a players ip
AP_RM_PLAYER_INFO_REQUEST_AUTH | List | Gives a user or usergroup access to request a players auth information
### Kick and Ban
Config Option | Value Type | Description
--- | :---: | :------:
AP_RM_PLAYER_KICK | List | Gives a user or usergroup access to kick players
AP_RM_PLAYER_MINUTES | List | Gives a user or usergroup access to ban players for minutes
AP_RM_PLAYER_HOURS | List | Gives a user or usergroup access to ban players for hours
AP_RM_PLAYER_DAYS | List | Gives a user or usergroup access to ban players for days
AP_RM_PLAYER_YEARS | List | Gives a user or usergroup access to ban players for years
### ForceClass
Config Option | Value Type | Description
--- | :---: | :------:
AP_RM_PLAYER_FORCECLASS | List | Gives a user or usergroup access to change the class of a player
### Give
Config Option | Value Type | Description
--- | :---: | :------:
AP_RM_PLAYER_GIVE_KEYCARD | List | Gives a user or usergroup access to give players keycards
AP_RM_PLAYER_GIVE_TOOL | List | Gives a user or usergroup access to give players tools
AP_RM_PLAYER_GIVE_WEAPON | List | Gives a user or usergroup access to give players weapons
AP_RM_PLAYER_GIVE_GRENADE | List | Gives a user or usergroup access to give players grenades
AP_RM_PLAYER_GIVE_AMMO | List | Gives a user or usergroup access to give players ammo
AP_RM_PLAYER_GIVE_OTHER | List | Gives a user or usergroup access to give players other items
### Admin Tools
Config Option | Value Type | Description
--- | :---: | :------:
AP_RM_ADMIN_OVERWATCH | List | Gives a user or usergroup access to enable or disable overwatch mode
AP_RM_ADMIN_GOD | List | Gives a user or usergroup access to enable or disable god mode
AP_RM_ADMIN_BYPASS | List | Gives a user or usergroup access to enable or disable bypass mode
AP_RM_ADMIN_BRING | List | Gives a user or usergroup access to bring players
AP_RM_ADMIN_GOTO | List | Gives a user or usergroup access to goto players
AP_RM_ADMIN_HEAL | List | Gives a user or usergroup access to heal players
AP_RM_ADMIN_LOCKDOWN | List | Gives a user or usergroup access to toggle lockdown mode
### Door Management
Config Option | Value Type | Description
--- | :---: | :------:
AP_RM_DOORS_OPEN_ALL | List | Gives a user or usergroup access to open all doors
AP_RM_DOORS_OPEN_ALL_LISTED | List | Gives a user or usergroup access to open all doors listed in remote admin
AP_RM_DOORS_OPEN_ALL_NOT_LISTED | List | Gives a user or usergroup access to open all doors not listed in remote admin
AP_RM_DOORS_OPEN_SINGLE | List | Gives a user or usergroup access to open a single door.
AP_RM_DOORS_CLOSE_ALL | List | Gives a user or usergroup access to close all doors
AP_RM_DOORS_CLOSE_ALL_LISTED | List | Gives a user or usergroup access to close all doors listed in remote admin
AP_RM_DOORS_CLOSE_ALL_NOT_LISTED | List | Gives a user or usergroup access to close all doors not listed in remote admin
AP_RM_DOORS_CLOSE_SINGLE | List | Gives a user or usergroup access to close a single door.
AP_RM_DOORS_LOCK_ALL | List | Gives a user or usergroup access to lock all doors
AP_RM_DOORS_LOCK_ALL_LISTED | List | Gives a user or usergroup access to lock all doors listed in remote admin
AP_RM_DOORS_LOCK_ALL_NOT_LISTED | List | Gives a user or usergroup access to lock all doors not listed in remote admin
AP_RM_DOORS_LOCK_SINGLE | List | Gives a user or usergroup access to lock a single door.
AP_RM_DOORS_UNLOCK_ALL | List | Gives a user or usergroup access to unlock all doors
AP_RM_DOORS_UNLOCK_ALL_LISTED | List | Gives a user or usergroup access to unlock all doors listed in remote admin
AP_RM_DOORS_UNLOCK_ALL_NOT_LISTED | List | Gives a user or usergroup access to unlock all doors not listed in remote admin
AP_RM_DOORS_UNLOCK_SINGLE | List | Gives a user or usergroup access to unlock a single door.
AP_RM_DOORS_DESTROY_ALL | List | Gives a user or usergroup access to destroy all doors
AP_RM_DOORS_DESTROY_ALL_LISTED | List | Gives a user or usergroup access to destroy all doors listed in remote admin
AP_RM_DOORS_DESTROY_ALL_NOT_LISTED | List | Gives a user or usergroup access to destroy all doors not listed in remote admin
AP_RM_DOORS_DESTROY_SINGLE | List | Gives a user or usergroup access to destroy a single door.
AP_RM_DOORS_TELEPORT| List | Gives a user or usergroup access to teleport to a door.