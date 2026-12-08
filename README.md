# LOGZ Admin

**LOGZ Romania · CS2 Season 2027**

[Community](https://www.logz.ro) | [Releases](https://github.com/MartyCSGO/LOGZ_ADMIN/releases)

**Season 2027 build target:** `2.7.2` (release candidate; matching release asset must be published separately).

**Profile:** Common / Competitive / Zombie

## Features

- Custom admin groups, permissions, priorities and chat formatting.
- MySQL-backed bans, comms and reports.
- Kick, ban, unban, gag, mute, silence, respawn, health, armor, team and map management.
- Season 2027: Workshop map support via LOGZ_ZombieMapManager 1.1.1 in managed Zombie mode; standard map behavior preserved.
- MySqlConnector 2.6.1 in the full release package.

## Commands

`!admins`, `!kick`, `!ban`, `!unban`, `!gag`, `!ungag`, `!mute`, `!unmute`, `!silence`, `!slay`, `!respawn`, `!hp`, `!armor`, `!rr`, `!spec`, `!setteam`, `!map`, `!report`, `css_logzadmin_whoami`, `css_logzadmin_reload`.

Workshop example: `!map zm_dust_elegant_2` (requires the compatible Zombie MapManager and enabled Workshop map).

Administrative commands require the appropriate permissions.

## Requirements

- Counter-Strike 2 dedicated server
- Metamod:Source and compatible CounterStrikeSharp
- .NET 10 runtime (Season 2027 test baseline: CounterStrikeSharp 1.0.381)

MySQL access is required for persistent moderation. Preserve live database credentials, admin groups and permissions. [LOGZ_AdminMenu](https://github.com/MartyCSGO/LOGZ_AdminMenu) is optional.

## Installation and updates

1. Download the matching full ZIP from Releases once available.
2. Stop the server and back up the existing plugin and configuration.
3. Extract the full archive at the server root or copy the plugin folder into `game/csgo/addons/counterstrikesharp/plugins/LOGZ_Admin/`.
4. Keep the DLL, .deps.json, bundled dependency DLLs and any runtimes directory together. Do not replace the server's CounterStrikeSharp API or .NET runtime.
5. Keep live JSON configuration and credentials. Start the server and check `css_plugins list` and logs.

## Version checking

The live `version.txt` is separate from the build target. Update it after the corresponding release asset is available. Its format is the released version on the first line and repository URL on the second.

Raw URL: https://raw.githubusercontent.com/MartyCSGO/LOGZ_ADMIN/main/version.txt

## License

LOGZ Romania Proprietary License. Binary distribution only; source is private. See LICENSE.md for applicable terms.

**Author:** Marty / LOGZ Romania
