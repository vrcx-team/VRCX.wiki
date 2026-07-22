### DBMerger
Merging VRCX databases is not recommended and may cause issues, ensure you've closed VRCX and backed up your `%AppData%\VRCX` folder before continuing.

When moving/renaming your `.sqlite3` files, do the same for `.sqlite3-shm` & `.sqlite3-wal` files, e.g.
```
VRCX.sqlite3     -> new.sqlite3
VRCX.sqlite3-shm -> new.sqlite3-shm
VRCX.sqlite3-wal -> new.sqlite3-wal
```

- Install Dotnet 10 runtime from [here](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- Download DBMerger from [here](https://github.com/vrcx-team/VRCX/releases/download/v2026.07.18/DBMerger.zip)
- Open cmd inside DBMerger folder.
- Example merge command `DBMerger.exe -o "C:\Users\user\Desktop\old.sqlite3" -n "C:\Users\user\Desktop\new.sqlite3"`
- Copy/rename your `new.sqlite3` to `%AppData%\VRCX\VRCX.sqlite3`

### Usage
The merger is like any command line tool. It cannot be used while VRCX is running. It takes the following args:
| Arg | Required? | Description |
| -------- | ----- | ------- |
| `-n, --new-db-path <new-db-path>` | Yes | The path of the new DB to merge the old onto. |
| `-o, --old-db-path <new-db-path>` | Yes | The path of the old DB to merge into the new. |
| `-d, -v, --debug, --verbose` | No | Add debug information to the output. [default: `False`] |
| `--import-config` | No | Imports the config values from the old database. This will override the config in the new database. [default: `False`] |
| `--version` | No | Show version information |
| `-?, -h, --help` | No | Show help and usage information |