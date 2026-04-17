# Installation

## Server-Side Installation

1. Download the latest release from the [Releases page](https://github.com/kenigvovan/CAN_claims/releases)
2. Place the mod `.zip` file into your server's `Mods` folder
3. Start the server - the mod will generate a default `claims.json` configuration file
4. Edit `claims.json` to customize settings (see [Configuration](Configuration))
5. Restart the server to apply changes

## Dependencies

- **Economy mods** - CAN Claims integrates with economy mod via the `SELECTED_ECONOMY_HANDLER` config option.

## First Launch

On first launch, the mod will create:
- `claims.json` - Main configuration file
- `claims.db` - SQLite database for persistent data
- `claims_permissions.json` - Permissions data
- `city_level_info.json` - City leveling configuration
- `alliance_level_info.json` - Alliance leveling configuration

All files are stored in the mod config directory by default, or in a custom path if `PATH_TO_DB_AND_JSON_FILES` is configured.
