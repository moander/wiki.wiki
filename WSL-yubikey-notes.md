
## Linux

Don't follow the old guides that recommend `BlackReloaded/wsl2-ssh-pageant`.

Use this one instead:
https://learn.microsoft.com/en-us/windows/wsl/connect-usb

Powershell:

```ps
usbipd list
```

```ps
usbipd bind --busid 1-10
usbipd attach --wsl --busid 1-10
```



```sh
gpg --card-status
```

```sh
gpg-connect-agent killagent /bye
gpg-connect-agent /bye
```

```sh
gpg --list-secret-keys --keyid-format LONG
```

![image](https://github.com/moander/wiki/assets/380191/d3caf272-908e-442b-90e5-af24f1de7459)

https://github.com/drduh/YubiKey-Guide?tab=readme-ov-file#replace-agents

## Windows

Install [Kleopatra](https://www.openpgp.org/software/kleopatra/)

Click "Smart cards" button, then "Generate keys". Select `25519` as algorithm.

```cmd
git config --global core.sshcommand "plink -agent"
git config --global gpg.program "c:\Program Files (x86)\GnuPG\bin\gpg.exe"
git config --global commit.gpgsign true
git config --global user.signingkey F45A1CCF8793280E
```

