# LOGZ_Admin

**Advanced administration and moderation for Counter-Strike 2, powered by CounterStrikeSharp.**

[![Version](https://img.shields.io/badge/Version-2.7.2%20preview-blue)](https://github.com/MartyCSGO/LOGZ_ADMIN/releases)
![Platform](https://img.shields.io/badge/Game-Counter--Strike%202-orange)
![.NET](https://img.shields.io/badge/.NET-10.0-512BD4)
![License](https://img.shields.io/badge/License-Proprietary-red)

[LOGZ Romania](https://www.logz.ro) · [Releases](https://github.com/MartyCSGO/LOGZ_ADMIN/releases) · [LOGZ_AdminMenu](https://github.com/MartyCSGO/LOGZ_AdminMenu)

LOGZ_Admin provides configurable staff ranks, permission management, chat formatting, persistent moderation records and player reports for LOGZ Romania and approved communities.

## 🚀 Versions

| Version | Status |
| --- | --- |
| 2.7.1 | Existing plugin baseline |
| 2.7.2 | Season 2027 build candidate: Workshop integration and dependency update |

### What's new in the 2.7.2 build

- Workshop map changes through LOGZ_ZombieMapManager in managed Zombie mode.
- Standard map validation retained for normal modes.
- CounterStrikeSharp API build reference updated to 1.0.376.
- MySqlConnector updated to 2.6.1.

The new build must be tested on the server before being promoted to a stable release. Download availability is shown in GitHub Releases.

## ✨ Features

- Configurable admin groups, priorities and CounterStrikeSharp permissions.
- Colored public and team chat, custom rank prefixes and dead-player indicators.
- Short admin clan tags with support for existing LOGZ Elo tags (e.g. `ADM LZ...`).
- Temporary and permanent MySQL bans, with reasons, expiry and removal records.
- Persistent gag, mute and silence records; text chat gag enforcement.
- Player reports saved in MySQL and sent to eligible online staff.
- Player management: kick, slay, respawn, HP, armor, team and spectator controls.
- Map changes and round restarts.
- Online admin list, permission diagnostics and group reload.
- Online version check and automatic creation of moderation tables.

## 📦 Release Type

This repository distributes **compiled binaries only**. LOGZ_Admin source code remains private.

A full release includes the plugin DLL, dependency manifest, required dependency DLLs and any necessary runtime-specific libraries. Install the complete release instead of copying only the main DLL when dependencies have changed.

## 🛠 Requirements

- Counter-Strike 2 Dedicated Server.
- Metamod:Source and a compatible CounterStrikeSharp installation with .NET 10.
- MySQL database and a dedicated database user with the required table and data permissions.
- Correct CounterStrikeSharp plugin and configuration paths.

### Related plugins

| Plugin | Purpose |
| --- | --- |
| [LOGZ_AdminMenu](https://github.com/MartyCSGO/LOGZ_AdminMenu) | Optional graphical administration menu |
| LOGZ_ZombieMapManager 1.1.1 | Required for managed Zombie Workshop map changes in 2.7.2 |
| LOGZ_Elo | Optional rank tag integration |

## 📥 Installation

1. Download the full ZIP for the desired version from GitHub Releases.
2. Stop the server and back up the existing plugin and configuration.
3. Extract the archive. Place the `LOGZ_Admin` plugin folder in:

   ```text
   game/csgo/addons/counterstrikesharp/plugins/LOGZ_Admin/
   ```

4. Keep `LOGZ_Admin.dll`, `LOGZ_Admin.deps.json`, `MySqlConnector.dll` and the other required bundled dependencies together. Keep the `runtimes/` directory if supplied. Do not overwrite the server's shared CounterStrikeSharp API or .NET runtime.
5. Start the server to generate missing configuration files, then configure the database and staff groups. Restart after changing database settings.
6. Run `css_plugins list` and verify the plugin version, database connection and table creation in the console.

## ⚙️ Configuration

Staff configuration directory:

```text
 game/csgo/addons/counterstrikesharp/configs/plugins/LOGZ_Admin/
 ├── admins.json
 ├── groups.json
 └── config.json
```

The plugin creates these files if missing. The database configuration is consumed through CounterStrikeSharp's `IPluginConfig` / `OnConfigParsed` mechanism; check the active framework-managed plugin configuration when editing connection settings. Do not assume the extra generated `config.json` is automatically read by `LoadFiles()`.

Database configuration keys:

```json
{
  "mysql_host": "127.0.0.1",
  "mysql_port": 3306,
  "mysql_database": "logz_cs2",
  "mysql_user": "logz_admin",
  "mysql_password": "REPLACE_LOCALLY",
  "mysql_sslmode": "VerifyFull"
}
```

This is an example, not a production configuration. Use TLS with a trusted server certificate and hostname verification where supported. Never publish database passwords, private SteamIDs or server tokens in GitHub.

## 💬 Commands

Commands can be executed from the server console using the `css_` prefix or, where supported, from in-game chat using `!`. Permissions are enforced by CounterStrikeSharp.

### Information and maintenance

| Command | Description |
| --- | --- |
| `!admins` / `css_logz_admins` | List online staff and groups |
| `css_logzadmin_whoami` | Show your group and permissions (in-game only) |
| `css_logzadmin_reload` | Reload staff groups and accounts (server console only) |
| `!adminmenu` | Show the quick command list; graphical menu supplied by LOGZ_AdminMenu |
| `!report <target> <reason>` | Report a player to eligible online staff (in-game only) |

### Moderation

| Chat command | Permission | Description |
| --- | --- | --- |
| `!kick <target> [reason]` | `@css/kick` | Kick a player |
| `!ban <target> <minutes/0> [reason]` | `@css/ban` | Temporary or permanent database ban |
| `!unban <steamid64> [reason]` | `@css/unban` | Remove an active ban |
| `!gag <target> <minutes/0> [reason]` | `@css/gag` | Block text chat |
| `!ungag <target/steamid64> [reason]` | `@css/gag` | Remove an active gag |
| `!mute <target> <minutes/0> [reason]` | `@css/mute` | Save a mute sanction |
| `!unmute <target/steamid64> [reason]` | `@css/mute` | Remove a saved mute sanction |
| `!silence <target> <minutes/0> [reason]` | `@css/mute` | Save gag and mute sanctions |

A duration of `0` means permanent. The current implementation enforces text gags; voice mute sanctions are stored but voice blocking is not implemented in this build. Do not rely on mute or silence for actual voice enforcement without a compatible implementation.

### Player and server management

| Chat command | Permission | Description |
| --- | --- | --- |
| `!slay <target>` | `@css/slay` | Slay player(s) |
| `!respawn <target>` | `@css/respawn` | Respawn player(s) |
| `!hp <target> <amount>` | `@css/hp` | Set health |
| `!armor <target> <amount>` | `@css/armor` | Set armor |
| `!spec <target>` | `@css/spec` | Move player(s) to spectator |
| `!setteam <target> <t/ct/spec>` | `@css/setteam` | Change team |
| `!map <mapname>` | `@css/changemap` | Change map |
| `!rr` | `@css/rr` | Restart round/match |

The main moderation and management commands also expose `css_logz_*` aliases. Target restrictions and immunity checks apply. Avoid forcing team changes or respawns during a live Zombie infection unless appropriate for the current round.

## 👥 Admin Groups & Permissions

Default group names in the plugin: `Fondator`, `Owner`, `CoOwner`, `Administrator`, `Moderator`, `Helper`, `VIP` and `Player`. Custom groups can be defined in `groups.json` and assigned by SteamID64 in `admins.json`.

Example group:

```json
[
  {
    "Name": "Moderator",
    "TabTag": "MOD",
    "ChatPrefix": "{Purple}[MOD]",
    "NameColor": "Purple",
    "MessageColor": "White",
    "Priority": 50,
    "Permissions": ["@logz/mod", "@css/kick", "@css/gag", "@css/mute"]
  }
]
```

Example staff assignment:

```json
[
  {
    "SteamId": "76561198000000000",
    "Name": "ExampleModerator",
    "Group": "Moderator"
  }
]
```

Examples are illustrative; merge them into your existing configuration rather than replacing all groups. Assign only the permissions each staff member needs. LOGZ_Admin replaces the effective permission flags for its configured groups; review interactions with other admin systems.

## 🎨 Chat & Scoreboard Integration

The plugin supports color tokens, custom prefixes, player name and message colors, separate team chat formatting and short clan tags. Where an existing LOGZ Elo tag is recognized, it can be combined with the admin tag. This does not replace the native CS2 scoreboard UI.

## 🗄 MySQL Integration

The plugin attempts to create these tables on startup:

| Table | Purpose |
| --- | --- |
| `logz_bans` | Ban records, expiry and removal history |
| `logz_comms` | Gag and mute records, expiry and removal history |
| `logz_reports` | Player reports and status/handling fields |

Use a dedicated database account, back up existing tables, and verify database connectivity. Reports are recorded with an initial `open` status; this version does not include a complete report review dashboard.

## 🧟 LOGZ MultiMode & Workshop Maps

In 2.7.1, `!map` validates standard maps through CounterStrikeSharp and uses `changelevel`.

In the 2.7.2 candidate, when the LOGZ launcher sets `LOGZ_BOOT_MODE=zombie`, the command delegates `zm_` map names to LOGZ_ZombieMapManager. Only maps enabled in the MapManager configuration should be selected.

```text
!maps
!map zm_dust_elegant_2
```

This requires the compatible launcher and MapManager. Workshop support is not a standalone feature of Admin 2.7.1.

## 🔄 Version Check

The plugin reads:

https://raw.githubusercontent.com/MartyCSGO/LOGZ_ADMIN/main/version.txt

Format: the released plugin version on line one, and the repository/download URL on line two. Update the file only after the matching binary release is available.

The current checker compares version strings for equality, not semantic ordering. A mismatch can therefore show `Plugin is outdated` even when a local build is newer than the published version.

## 📌 Known Notes

- The 2.7.2 candidate requires live verification of Workshop map changes and MySQL connectivity.
- Voice mute enforcement needs further development.
- Avoid duplicate command registrations with other plugins (including `!adminmenu` and `!admins`).
- The group reload command reloads staff accounts and groups; use a server restart for database setting changes.

## 🔒 License

**LOGZ Romania Proprietary License.** Copyright (c) 2026 Marty / LOGZ Romania. All rights reserved.

Use is restricted to LOGZ Romania or officially approved projects. Source code is private. See [LICENSE.md](LICENSE.md) for the applicable terms.

## 👤 Author

**Marty — LOGZ Romania**

Website: https://www.logz.ro

GitHub: https://github.com/MartyCSGO
