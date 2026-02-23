# Getting Started
To use Gorilla, you just need a web server and some Windows clients.

## Web Server
Gorilla uses any basic web server to host content for clients to download. Any web server that responds to https requests should work.

Your web server will need to host at least one catalog, manifest, and package structured like this:
```bash
[web root]
├── manifests
│   ├── *.yaml
├── catalogs
│   ├── *.yaml
└── packages
    ├── *.nupkg
    ├── *.msi
    ├── *.exe
    └── *.ps1
```

## Windows Clients
These are the devices where you want to install and manage applications. They just need a copy of the [gorilla binary](https://github.com/1dustindavis/gorilla/releases) and a [config file](https://github.com/1dustindavis/gorilla/wiki/Client-Configuration).

Useful references:

* [Gorilla Windows Service](https://github.com/1dustindavis/gorilla/wiki/Gorilla-Windows-Service)
* [Manifests](https://github.com/1dustindavis/gorilla/wiki/Manifests)
* [App Catalog (Pre-Release)](https://github.com/1dustindavis/gorilla/wiki/App-Catalog-(Pre-Release))

#### Running Gorilla
Gorilla must run as an administrator. In production, it would probably be ran as a scheduled task or service, but for testing you can open a PowerShell or CMD window as an administrator and run C:\path\to\gorilla.exe.

Run `gorilla.exe -help` displays a help message with available arguments

Logs are written to `%ProgramData%\gorilla\gorilla.log` and a json report is written to `%ProgramData%\gorilla\GorillaReport.json`

## Repo Admin Tools
For tools to help with repo administration, see [Repo Admin Tools](https://github.com/1dustindavis/gorilla/wiki/Repo-Admin-Tools), which includes `-build` / `-import` usage.
