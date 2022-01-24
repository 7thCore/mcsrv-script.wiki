# Download the script and install it
Log in to your server with ssh and execute:

```
git clone https://github.com/7thCore/mcsrv-script
```

Copy the mcsrv script to /usr/bin

```
cp ./mcsrv-script.bash /usr/bin/mcsrv-script
```

# User and folder structure creation

Create the mcsrv user

```
useradd --system -g mcsrv -d /srv/mcsrv/ -s /bin/bash mcsrv
```

Create the folder structure for the server:

```
mkdir -p /srv/mcsrv/{config,updates,backups,logs,tmpfs}
mkdir -p /srv/mcsrv/.config/systemd/user
```

# Service and timer installation

Copy all the .service and .timer files to the user directory

```
cp ./*.service /srv/mcsrv/.config/systemd/user/
cp ./*.timer /srv/mcsrv/.config/systemd/user/
```

# Bash profile installation and permissions configuration

Copy the bash profile to the mcsrv directory

```
cp ./bash_profile /srv/mcsrv/.bash_profile
```

Give file permissions to the user

```
chown -R mcsrv:mcsrv /srv/mcsrv
```

# Configure user service

Start the user service and enable linger

```
loginctl enable-linger mcsrv
systemctl start user@$(id -u mcsrv).service
```

# User login and script configuration

```
sudo -i -u mcsrv
mcsrv-script config_script
```

-------------------------