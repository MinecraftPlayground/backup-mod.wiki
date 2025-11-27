# Configuration File
You can customize the behavior of the backup mod by changing the config file.

```yml
path: "./backup"
fileBlacklist:
  - server.jar
```

## `path`
- default: `"./backup"`

Path to the folder where backup files should be saved. This can be both, an absolute or relative path to the game folder. If the path is relative, it defaults to the current working directory, aka. to the directory where the `server.jar` sits in.

<br>

## `fileBlacklist`
- default: `[]`

Exclude files form being backed up. This is a relative path to the current working directory.
> [!NOTE]
> - The `session.lock` file inside the `world` folder will always be excluded.
> - The folder specified for `path` will always be excluded. This prevents the mod from backing up its own backups.

## `schedule`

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