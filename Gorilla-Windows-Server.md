# Gorilla Windows Server

This page covers running Gorilla as a long-lived Windows service ("server" process) and interacting with it through service commands.

## What it does

When Gorilla runs in service mode, it:

* Executes normal managed install/update processing on a schedule.
* Exposes a named-pipe command endpoint for on-demand actions.
* Maintains a local service manifest at `%ProgramData%\gorilla\service-manifest.yaml` (or under your configured `app_data_path`).

## Service-related config keys

These keys are optional and have defaults:

```yaml
service_name: gorilla
service_interval: 1h
service_pipe_name: gorilla-service
```

`service_interval` uses Go duration format (examples: `30m`, `1h`, `2h`).

## Install and manage the service

Run these from an elevated PowerShell/CMD prompt:

```powershell
gorilla.exe -c C:\ProgramData\gorilla\config.yaml -serviceinstall
gorilla.exe -c C:\ProgramData\gorilla\config.yaml -servicestart
gorilla.exe -c C:\ProgramData\gorilla\config.yaml -servicestatus
gorilla.exe -c C:\ProgramData\gorilla\config.yaml -servicestop
gorilla.exe -c C:\ProgramData\gorilla\config.yaml -serviceremove
```

## Run directly in service mode (foreground)

```powershell
gorilla.exe -c C:\ProgramData\gorilla\config.yaml -service
```

This is useful for troubleshooting.

## Service command API (named pipe client)

Use `-S` / `-servicecmd` to send a command to a running Gorilla service:

```powershell
gorilla.exe -c C:\ProgramData\gorilla\config.yaml -S ListOptionalInstalls
gorilla.exe -c C:\ProgramData\gorilla\config.yaml -S InstallItem:VLC
gorilla.exe -c C:\ProgramData\gorilla\config.yaml -S RemoveItem:VLC
gorilla.exe -c C:\ProgramData\gorilla\config.yaml -S StreamOperationStatus:<operationId>
```

## Logs

By default Gorilla writes process logs to:

* `%ProgramData%\gorilla\gorilla.log`

If `app_data_path` is set, log files are written under that path.
