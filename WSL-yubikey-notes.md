Install [Kleopatra](https://www.openpgp.org/software/kleopatra/)

Click "Smart cards" button, then "Generate keys". Select `25519` as algorithm.


```sh
gpg --card-status
```

```sh
gpg-connect-agent killagent /bye
gpg-connect-agent /bye
```

