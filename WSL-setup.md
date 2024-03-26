# Install WSL

In `cmd.exe` run:

```bat
wsl.exe --install Ubuntu-22.04
```

# Setup WSL

## Docker

Open [Docker Desktop](https://docker.com) and enable WSL integration for your newly installed Ubuntu.

<img width="554" alt="image" src="https://github.com/moander/wiki/assets/380191/810cc961-f160-4815-9ff5-ec07bbf12fc5">


## sudo Windows Hello

```sh
mkdir ~/wsl-hello
cd ~/wsl-hello
wget http://github.com/nullpo-head/WSL-Hello-sudo/releases/latest/download/release.tar.gz
tar xvf release.tar.gz
cd release
./install.sh
```

Verify in a new terminal by running:

```sh
sudo echo hello
```

### Remove user's password:

NOTE! Do not run this command before you have verified that sudo echo hello works in a new terminal.

```sh
sudo passwd -l $USER
```

## Copy files from your old environment

* `~/.ssh` contains your git signing key
* `~/.microsoft` contains dotnet user-secrets

## /etc/wsl.conf

```sh
sudo tee /etc/wsl.conf << EOT
[boot]
systemd=true

[network]
generateResolvConf = false
EOT
```

## /etc/resolv.conf

```sh
echo nameserver 1.1.1.1 | sudo tee /etc/resolv.conf
```

## apt-get install

```sh
sudo apt update

sudo apt install -y nmap gh make redis gcc apt-transport-https ca-certificates gnupg wget curl
```

## Install gcloud cli

```sh
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee /etc/apt/sources.list.d/google-cloud-sdk.list
sudo apt-get update && sudo apt-get install -y google-cloud-cli kubectl google-cloud-cli-gke-gcloud-auth-plugin
echo 'source <(kubectl completion bash)' >>~/.bashrc
```

```sh
gcloud auth login
```

## git config

Choose "http" as auth method when logging in to github:

```sh
gh auth login
```

```sh
tee ~/global.gitignore << EOT
Thumbs.db
.DS_Store
*.swp
**/*:Zone.Identifier
**/*:SmartScreen

Thumbs.db
.DS_Store
*.swp
**/*:Zone.Identifier
**/*:SmartScreen

quasar.config.js.temporary.*
EOT
```

```sh
git config --global user.email $USER@outlook.com  # replace me
git config --global user.name $USER               # replace me

git config --global pull.rebase true
git config --global alias.co checkout
git config --global alias.b branch
git config --global alias.s status
git config --global alias.c commit
git config --global alias.rb rebase
git config --global alias.cp cherry-pick

git config --global user.signingkey ~/.ssh/gitsign_ed25519.pub
git config --global core.excludesfile ~/global.gitignore
git config --global core.editor "code --wait"
git config --global init.defaultbranch main
git config --global gpg.format ssh
git config --global commit.gpgsign true
```

### Git signing key

If you don't have an existing key in your `.ssh` folder, run:

```sh
test -f ~/.ssh/gitsign_ed25519 || ssh-keygen -t ed25519 -q -N "" -f ~/.ssh/gitsign_ed25519
```

#### Add signing key to your Github account

NOTE! You must choose signing key when adding a new key.

* Do not use the same key for signing and authentication!

Output key you need to add in your Github account:

```sh
cat ~/.ssh/gitsign_ed25519.pub
```

Go to https://github.com/settings/ssh/new

<img width="312" alt="image" src="https://github.com/moander/wiki/assets/380191/51f54784-50a9-49e9-b9cb-9e5349236ea0">


# nodenv

```sh
git clone https://github.com/nodenv/nodenv.git ~/.nodenv
mkdir -p ~/.nodenv/plugins
git clone https://github.com/nodenv/node-build.git ~/.nodenv/plugins/node-build
cd ~/.nodenv
./src/configure
make -C src
cd -
```

# .bashrc

```sh
tee -a ~/.bashrc << EOT
# BEGIN MY WSL
alias rm="rm -i"
alias mv="mv -i"
alias cp="cp -i"
alias pn=pnpm
alias nskube='kubectl config set-context --current --namespace'

export BUILDKIT_PROGRESS=plain
export INITIAL_ADMIN_EMAIL=

# nodenv
export PATH="\$HOME/.nodenv/bin:\$PATH"
eval "\$(nodenv init - bash)"

# END MY WSL
EOT
```

```sh
source ~/.bashrc
```

```sh
nodenv install 20.11.1
nodenv global 20.11.1
```

Create a new terminal and verify nodenv installation by running:

```sh
npm i -g pnpm
```

## dotnet

Install Microsoft apt repo:

```sh
declare repo_version=$(if command -v lsb_release &> /dev/null; then lsb_release -r -s; else grep -oP '(?<=^VERSION_ID=).+' /etc/os-release | tr -d '"'; fi)
wget https://packages.microsoft.com/config/ubuntu/$repo_version/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm -f packages-microsoft-prod.deb
```

Install .NET SDK:

```sh
sudo apt update
sudo apt install -y dotnet-sdk-8.0
```
