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

# Chocolatey Extensions
Some applications may also require extensions within chocolatey (Ex: Google Chrome). You may want to allow Gorilla to install this as well.

```
ChocolateyCoreExtension:
  dependencies:
    - Chocolatey
  display_name: Chocolatey Core Extension
  check:
    file:
      - path: C:\ProgramData\chocolatey\extensions\chocolatey-core\chocolatey-core.psm1
        hash: 376E6EDA567DDDD6AA70CFC9EC5380CE0EB1383BE83C2FBDC87F6FC79252E4E8
  installer:
    hash: ed7a281f45a61150df0e1414651bca8501004c56deb43439c075f1ba58aff70a
    location: packages/chocolatey/extensions/core/chocolatey-core.extension.1.3.3.nupkg
    type: nupkg
  version: 1.3.3
```

With extensions, you will more than likely want to use the SHA256 hash of the `.psm1` file as your source of truth.