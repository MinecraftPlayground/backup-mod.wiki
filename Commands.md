# `/backup <operation>`

## `start [<comment>]`
Start a new backup.

You can add an optional comment to the backup.
> Ex. `/backup start "House is done!"`

## `restore (latest|<name>)`
Restore a backup.
> Ex. `/backup restore latest` or `/backup restore "2025.07.20_14-30-20.zip"`

## `abort`
Terminate the current action (ex. making a current backup or restoring a current backup).

## `list`
Lists all available backups.

## `info <name>`
Get information about a backup.
> Ex. `/backup info "2025.07.20_14-30-20.zip"` outputs:
> ```
> Backup "2025.07.20_14-30-20.zip"
> *House is done!*
>
> Date: 20.07.2025
> Time: 14:30:20
> Size: 2.4GB
> Files:
>   - level.dat
>   - ...
> 
> [Copy to clipboard]
> ```

## `cleanup`
Start a cleanup procedure (deletes all old backups according to the config).

## `delete <name>`
Delete a backup.
> Ex. `/backup delete "2025.07.20_14-30-20.zip"`