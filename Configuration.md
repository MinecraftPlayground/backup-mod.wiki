# Configuration File
You can customize the behavior of the backup mod by changing the config file.

## `path`
```yml
path: "./backup"
```

Path to the folder where backup files should be saved. This can be both, an absolute or relative path to the game folder. If the path is relative, it defaults to the current working directory, aka. to the directory where the `server.jar` sits in.

<br>

## `fileBlacklist`
```yml
fileBlacklist: []
```

Exclude files form being backed up. This is a relative path to the current working directory.
> ![NOTE]
> The `session.lock` file inside the `world` folder will always be excluded.