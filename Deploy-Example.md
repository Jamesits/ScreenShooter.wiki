From a Ubuntu 18.04 server installation.

## Deploy

### Prepare Environments

```shell
mkdir /var/ScreenShooter
chown nobody /var/ScreenShooter
mkdir /etc/ScreenShooter
touch /etc/ScreenShooter/config.toml
mkdir /opt/ScreenShooter
```

### Azure DevOps CD

* Use .net Core SDK 2.1.403 (the Runtime option has bug, do not use)
* Download Build Artifacts: `**/ScreenShooter.zip`, save to `$(System.ArtifactsDirectory)`
* Bash script

```shell
set -eu
systemctl stop ScreenShooter.service
mkdir -p /opt/ScreenShooter
cd /opt/ScreenShooter
rm -rf ./*
unzip $SYSTEM_ARTIFACTSDIRECTORY/ScreenShooter/ScreenShooter.zip
systemctl start ScreenShooter.service
systemctl status ScreenShooter.service
```

### Service

```
# /etc/systemd/system/ScreenShooter.service
[Unit]
Description=ScreenShooter
After=network-online.target

[Service]
ExecStart=/opt/vstsagent/_work/_tool/dncs/2.1.403/x64/dotnet /opt/ScreenShooter/ScreenShooter.dll --config /etc/ScreenShooter/config.toml
Environment=DOTNET_CLI_HOME=/tmp
User=nobody
WorkingDirectory=/var/ScreenShooter
KillMode=process
KillSignal=SIGTERM
TimeoutStopSec=5min

[Install]
WantedBy=multi-user.target
```