Create a `global.gitignore` file in your home directory

```
Thumbs.db
.DS_Store
**/*:Zone.Identifier
**/*:SmartScreen
```

### Bash

```sh
nano ~/global.gitignore

git config --global core.excludesFile '~/global.gitignore'
```

### Windows

If you're using WSL, run this command in `cmd.exe` and the above (bash) command in Ubuntu.

```cmd
notepad "%USERPROFILE%\global.gitignore"

git config --global core.excludesFile "%USERPROFILE%\global.gitignore"
```
