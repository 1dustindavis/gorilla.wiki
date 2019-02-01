Since all `.nupkg` installations require chocolatey, you may find yourself in a situation where you want to initially install chocolatey with Gorilla.

Instructions:
1. Download the powershell script from https://chocolatey.org/install.ps1
2. Get the SHA256 hash of the file.
3. Create an entry in your catalogs, similar to the following

```
Chocolatey:
  display_name: Chocolatey
  check:
    file:
      - path: C:\ProgramData\chocolatey\choco.exe
  installer:
    hash: 1cf9d9364b2bd8748dc3038db7053e72e31382b5bac0c91afa43e86e72d9d620
    location: packages/chocolatey/chocolatey_installer-1.0.ps1
    type: ps1
  version: 1.0
```

Optionally you may want to pass the version of the choco binary. Gorilla will not re-install the software if a newer version is already installed

```
  check:
    file:
      - path: C:\ProgramData\chocolatey\choco.exe
        version: 0.10.11.0
```