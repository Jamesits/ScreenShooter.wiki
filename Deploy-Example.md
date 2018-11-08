```shell
mkdir /var/ScreenShooter
chown nobody /var/ScreenShooter
mkdir /etc/ScreenShooter
touch /etc/ScreenShooter/config.toml
mkdir /opt/ScreenShooter
```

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