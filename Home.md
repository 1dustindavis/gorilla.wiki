# Getting Started

To use Gorilla, you just need some Windows clients and a web server.

## Windows Clients

These are the devices where you want to install and manage applications. Gorilla is typically installed as a service or scheduled task to run every 60-120 minutes.

The current packaged release can be downloaded here: https://github.com/1dustindavis/gorilla/releases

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
