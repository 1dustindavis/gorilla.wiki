### Server Directory Setup

All files can be served from any standard web server with a directory structure like this:

```bash
[web root]
├── manifests
│   ├── *.yaml
├── catalogs
│   ├── *.yaml
└── packages
    ├── *.nupkg
    ├── *.msi
    └── *.exe
```

### Configuring Your Windows Endpoint
The Windows device will need a copy of the [Gorilla binary](https://github.com/1dustindavis/gorilla/releases/latest) and a configuration file ([example](https://github.com/1dustindavis/gorilla/blob/master/examples/example_config.yaml)). The configuration file should either be in the default location(`C:\ProgramData\gorilla\config.yaml`) or passed to the binary like this `--config C:\path\to\config.yaml`.

### Running Gorilla
Gorilla must run as an administrator. In production, it would probably be ran as a scheduled task or service, but for testing you can open a PowerShell or CMD window as an administrator and run `C:\path\to\gorilla.exe`. Logs are written to `C:\ProgramData\gorilla\gorilla.log`

* `-help` displays a help message with available arguments
* `-config C:\path\to\config.yaml` accepts a path to a configuration file
* `-verbose` will cause INFO level logs to print to stdout
* `-debug` will cause additional information to print to stdout and disk