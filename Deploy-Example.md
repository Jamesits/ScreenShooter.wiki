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
rm -f /etc/ScreenShooter/NLog.config
ln -s /etc/ScreenShooter/NLog.config /opt/ScreenShooter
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
TimeoutStopSec=5min
RestartSec=15
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

## Bugfix

### Unable to launch Chromium?
```shell
chmod +x /var/ScreenShooter/.local-chromium/Linux-*/chrome-linux/chrome
```

### missing Chromium dependencies?

```shell
apt update
# basically you need to install every dependency of Chromium
apt install xorg libnss3 libxss1 libasound2
# you need a CJK font and a emoji font to display some pages correctly
apt install fonts-wqy-zenhei fonts-emojione
```

or just install a Chromium from your package manager and all its dependencies will be pulled in.

### Debugging log

Config put under `/opt/ScreenShooter/NLog.config` (case sensitive)

```xml
<?xml version="1.0" encoding="utf-8"?>

<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://www.nlog-project.org/schemas/NLog.xsd http://www.nlog-project.org/schemas/NLog.xsd"
      autoReload="true"
      throwExceptions="false"
      internalLogLevel="Off" internalLogFile="c:\temp\nlog-internal.log">
  <targets>
    <target name="logconsole" xsi:type="Console" />
    <target xsi:type="ColoredConsole" name="coloredConsole" useDefaultRowHighlightingRules="true" errorStream="true"
            detectConsoleAvailable="false"
            layout="${level:uppercase=true}|${logger:shortName=true}|${message}">
    </target>
  </targets>
  <rules>
    <logger name="*" minlevel="Debug" writeTo="coloredConsole" />
  </rules>
</nlog>
```

### Notes

Don't launch as root

```
Nov 08 15:07:07 ScreenShooterBot dotnet[17908]: Exception:
Nov 08 15:07:07 ScreenShooterBot dotnet[17908]: PuppeteerSharp.ChromiumProcessException: Failed to launch Chromium! [1108/150707.522503:ERROR:zygote_host_impl_linux.cc(89)] Running as root without --no-sandbox is not supported. See https://crbug.com/638180.
Nov 08 15:07:07 ScreenShooterBot dotnet[17908]:    at PuppeteerSharp.ChromiumProcess.State.StartingState.StartCoreAsync(ChromiumProcess p)
Nov 08 15:07:07 ScreenShooterBot dotnet[17908]:    at PuppeteerSharp.Launcher.LaunchAsync(LaunchOptions options)
Nov 08 15:07:07 ScreenShooterBot dotnet[17908]:    at ScreenShooter.Actuator.HeadlessChromeActuator.CapturePage(String url, Guid sessionId) in D:\a\1\s\ScreenShooter.Actuator\HeadlessChromeActuator.cs:line 37
Nov 08 15:07:07 ScreenShooterBot dotnet[17908]:    at ScreenShooter.Program.Connect(Object sender, EventArgs e) in D:\a\1\s\ScreenShooter\Program.cs:line 157
```