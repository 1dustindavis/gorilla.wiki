To use Gorilla, you will need a basic web server and a Windows device(only tested on Win10 x64)

# On Your Web Server
Your web server will need to host at least one catalog, manifest, and package (**examples**).

## Catalogs


## Manifests


# Windows Device
The Windows device will need a copy of the [Gorilla binary](https://github.com/1dustindavis/gorilla/releases/latest) and a configuration file (**example**). The configuration file should either be in the default location(`C:\ProgramData\gorilla\config.yaml`) or passed to the binary like this `--config C:\path\to\config.yaml`.

## Configuration
* `url` is the directory that includes all of the manifests.
* `manifest` is the manifest that is assigned to this machine.
* `cachepath` is Gorilla's working directory, and may store copies of manifests, catalogs, or packages. If `cachepath` is not provided, it will default to `%ProgramData%/gorilla/cache`

## Running Gorilla
Gorilla must run as an administrator. In production, it would probably be ran as a scheduled task or service, but for testing you can open a PowerShell or CMD window as an administrator and run `C:\path\to\gorilla.exe`. Logs are written to `C:\ProgramData\gorilla\gorilla.log`

* `-help` displays a help message with available arguments
* `-config C:\path\to\config.yaml` accepts a path to a configuration file
* `-verbose` will cause INFO level logs to print to stdout
* `-debug` will cause additional information to print to stdout and disk