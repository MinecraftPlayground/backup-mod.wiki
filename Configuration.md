# Configuration File
You can customize the behavior of the backup mod by changing the config file.

This is an example on how the config file could look like:
```yml
path: "./server_backups"
schedule:

files:
  exclude:
    - server.jar
```

## `path`
- default: `"./backup"`

Path to the folder where backup files should be saved. This can be both, an absolute or relative path to the game folder. If no absolute path is specified, it defaults to the current working directory, aka. to the directory where the `server.jar` sits in.

<br>

## `schedule`
Specify on what `cron` schedule the server should make updates.

<br>

## `files`
### `include`
- default: `[]`

Specify paths that should be included in the backup. This is a relative path to the current working directory. You can also specify glob patterns. If no paths are specified the server will backup all files inside the current working directory.

### `exclude`
- default: `[]`

Specify paths that should be excluded from the backup. This is a relative path to the current working directory. You can also specify glob patterns.
> [!NOTE]
> - Excluded paths have a HIGHER precedence than paths included, `exclude` will win over `include` if a path is matched in both `include` and `exclude`.
> - The `session.lock` file inside the `world` folder will always be excluded.
> - The folder specified for `path` will always be excluded. This prevents the mod from backing up its own backups.

## `compression`

### `level`

### `format`

## `notify`

## `backupsToKeep`

## `maxAge`

## `maxFolderSize`

## `doBackupOn:`

### `schedule`

### `doBackupsOnEmptyServer` -> `noPlayersOnline`

### `shutdownBackup` -> `shutdown`