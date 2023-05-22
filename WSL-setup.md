### /etc/wsl.conf

```ini
[boot]
systemd=true

[interop]
appendWindowsPath = false
```

Enable `code` command after disabling `appendWindowsPath`

```sh
sudo ln -s '/mnt/c/Users/REPLACE_ME/AppData/Local/Programs/Microsoft VS Code/bin/code' /usr/local/bin/code
```

### Docker Desktop
![image](https://github.com/moander/wiki/assets/380191/86378d01-332c-4a6b-bd1c-4841f32bf0d7)
