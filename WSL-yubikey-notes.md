
https://learn.microsoft.com/en-us/windows/wsl/connect-usb

## Linux

```sh
gpg --card-status
```

```sh
gpg-connect-agent killagent /bye
gpg-connect-agent /bye
```


## Windows

Install [Kleopatra](https://www.openpgp.org/software/kleopatra/)

Click "Smart cards" button, then "Generate keys". Select `25519` as algorithm.

```cmd
git config --global core.sshcommand "plink -agent"
git config --global gpg.program "c:\Program Files (x86)\GnuPG\bin\gpg.exe"
git config --global user.email "moander@outlook.com"
git config --global user.name moander
```

