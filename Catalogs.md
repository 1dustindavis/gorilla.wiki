A catalog contains details on all available packages. These details tell gorilla how to install or uninstall an item and how to determine if it is already installed or up-to-date.

Each catalog should only contain a single instance of each unique item. If you need to support multiple versions of an item, you should give each version a unique name.

Catalogs are in yaml format and each package is represented by the package name with a nested object containing the package details.

* [Supported Keys](#supported-keys)
  * [Status Checks](#status-checks)
  * [Installers](#installers)
  * [Uninstallers](#uninstallers)
  * [AppX/MSIX Status Checks](#appxmsix-status-checks)
  * [nupkg package id resolution](#nupkg-package-id-resolution)
  * [Preinstall Scripts](#preinstall-scripts)
  * [Postinstall Scripts](#postinstall-scripts)
* [Example Catalog](#example-catalog)


# Supported Keys
```yaml
dependencies:
  - example_dep
display_name: Example App
version: 1.2.3
```

* `dependencies` is an optional array of package names that should be installed before this package.
* `display_name` should be a human-readable name, but is not currently used.
* `version` should be the version of the application. For `nupkg` installs/uninstalls it is used to help resolve the package id.

### Status Checks
File Checks
```yaml
check:
  file:
  - path: C:\example1.exe
    version: 1.2.3
  - path: C:\example2.conf
    hash: 6A785ADC0263238DAB3EB37F4C185C8FBA7FEB5D425D034CA9864F1BE1C1B473
```

* `path` is a path to a file that must exist for the item to be considered installed.
* `version` is an optional version of the file that can be found by looking at the "Details" tab of the file's properties window.
* `hash` is an optional sha256 of the item that is expected at `path`.

Multiple file paths can be used to determine if the item is considered installed, and the expected YAML format of the `file` key is a sequence of mappings.

You can get the hash of a file with Powershell. See below for an example.

```
PS C:\> Get-FileHash $pshome\powershell.exe | Format-List
Algorithm : SHA256
Hash      : 6A785ADC0263238DAB3EB37F4C185C8FBA7FEB5D425D034CA9864F1BE1C1B473
Path      : C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
```

Script Checks
```yaml
check:
  script: |
    $message = "hello world!"
    echo $message
    exit 0
```

* `script` is a PowerShell code block that will be executed to determine if the package should be installed. Any non-zero exit code will be considered installed. Non-zero exit means that gorilla does not need to install the item.

Registry Checks
```yaml
check:
  registry:
    name: Example App
    version: 1.2.3
```

* `name` is the `DisplayName` of the item, exactly as it appears in the registry under `HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\`.
* `version` is the `DisplayVersion` of the item, exactly as it appears in the registry under `HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\`.

AppX/MSIX Status Checks
```yaml
check:
  appx:
    name: com.tinyspeck.slackdesktop
    version: 4.49.81.0
```

* `name` is the `DisplayName` of the AppX package, as it appears from `Get-AppxProvisionedPackage -Online`.
* `version` is the expected version string of the AppX package.

### Installers
```yaml
installer:
  arguments:
     - /L=1033
     - /S
  hash: ce6c93417489d6c1f205422a4a9e8d5181d1ac24b6bcae3bd68ec225efdab12e
  location: packages/apps/example_installer.exe
  package_id: ExamplePackage
  type: exe
```

* `arguments` is an optional list of arguments to pass to the installer. Supported by msi, exe, and msix installers.
* `hash` is a **required** sha256 hash of the file located at `location`.
* `location` is **required** and should be the path to the package, relative to the `url` provided in the configuration file.
* `package_id` is optional, and only used for `nupkg`. It is recommended to avoid ambiguous package id detection.
* `type` is **required** type of installer located at `location` and can be `nupkg`, `msi`, `exe`, `ps1`, or `msix`.

### Uninstallers
```yaml
uninstaller:
  arguments:
     - /S
     - /noreboot
  hash: f3b4bb8bc7d47036674c1ed04713c720530f180e08da786fbcaf34c18be18dca
  location: packages/apps/example_uninstaller.exe
  package_id: ExamplePackage
  type: exe
```

* `arguments` similar to `installer: arguments`, but used when the item is configured as a `managed_uninstall`.
* `hash` similar to `installer: hash`, but used when the item is configured as a `managed_uninstall`.
* `location` similar to `installer: location`, but used when the item is configured as a `managed_uninstall`.
* `package_id` similar to `installer: package_id`, but used when the item is configured as a `managed_uninstall`.
* `type` similar to `installer: type`, but used when the item is configured as a `managed_uninstall`.

For `msix` type, only `type: msix` is required in the uninstaller block — `location` and `hash` are not needed, since uninstall uses the package name from `check.appx.name`.

### nupkg package id resolution

For `nupkg` items, set `package_id` explicitly when possible.

If `package_id` is not provided, Gorilla auto-detects using:

* `choco list --id-only`
* `--version=<catalog version>` when `version` is present

If auto-detection returns multiple ids or no id, Gorilla logs a warning and skips the item.

### Preinstall Scripts
```yaml
preinstall_script: |
  $message = "this preinstall script is executed before package installation command"
  echo $message
```
* `preinstall_script` is a PowerShell code block that will be executed prior to package installation. Any non-zero exit code will be result in the termination of the package installation.

### Postinstall Scripts
```yaml
postinstall_script: |
  $message = "this postinstall script is executed after package installation command"
  echo $message
```
* `postinstall_script` is a PowerShell code block that will be executed post package installation. This script will be executed regardless of the exit code of the package installation.

# Example Catalog
```yaml
---
GoogleChrome:
  display_name: Google Chrome
  check:
    registry:
      name: Google Chrome
      version: 68.0.3440.106
  installer:
    hash: ce9c44417489d6c1f205422a4b9e8d5181d1ac24b6dcae3bd68ec315efdeb18b
    location: packages/google-chrome/GoogleChrome.68.0.3440.106.nupkg
    package_id: GoogleChrome
    type: nupkg
  version: 68.0.3440.106

ColorPrinter:
  dependencies:
    - Canon-Drivers
  display_name: Color Printer
  installer:
    hash: a8b4ff8bc7d77036644c1ed04713c550550f180e08da786fbca784818b918dac
    location: packages/colorprinter.1.0.nupkg
    package_id: colorprinter
    type: nupkg
  version: 1.0

CanonDrivers:
  display_name: Canon Printer Drivers
  installer:
    hash: ca784818b91850f180e08da786ac1ed04713c5a8b4ff8bc7d77036644dac505aec
    location: packages/Canon-Drivers.1.0.nupkg
    package_id: Canon-Drivers
    type: nupkg
  version: 1.0

Chocolatey:
  display_name: Chocolatey
  check:
    file:
      - path: C:\ProgramData\chocolatey\bin\choco.exe
        hash: bd82a10e75c5be624d916557b3d711a867d40bedd7b9e4be862eadb74f622e37
  installer:
    location: packages/chocolatey/chocolateyInstall.ps1
    hash: 38cf17a230dbe53efc49f63bbc9931296b5cea84f45ac6528ce60767fe370230
    type: ps1
  version: 1.0

ChefClient:
  display_name: Chef Client
  check:
    script: |
      $latest = "14.3.37"
      $chefPath = "C:\opscode\chef\bin\chef-client.bat"
      If (![System.IO.File]::Exists($chefPath)) {
        exit 0
      }
      $current = C:\opscode\chef\bin\chef-client.bat --version
      $current = $current.Split(" ")[1]
      $upToDate = [System.Version]$current -ge [System.Version]$latest
      If ($upToDate) {
        exit 1
      } Else {
        exit 0
      }
  installer:
    location: packages/chef-client/chef-client-14.3.37-1-x64.msi
    hash: f5ef8c31898592824751ec2252fe317c0f667db25ac40452710c8ccf35a1b28d
    type: msi
  uninstaller:
    location: packages/chef-client/chef-client-14.3.37-1-x64.msi
    hash: f5ef8c31898592824751ec2252fe317c0f667db25ac40452710c8ccf35a1b28d
    type: msi
  version: 14.3.37

vlc:
  display_name: VLC
  check:
    file:
      - path: C:\Program Files (x86)\VideoLAN\VLC\vlc.exe
        version: 3.0.3
  installer:
    location: packages/apps/vlc/vlc-3.0.3-win32.exe
    hash: 65bf42b15a05b13197e4dd6cdf181e39f30d47feb2cb6cc929db21cd634cd36f
    arguments: 
     - /L=1033
     - /S
    type: exe
  uninstaller:
    location: packages/apps/vlc/vlc-3.0.3-uninstall.exe
    hash: 676dcb69da99728feb8af3231e863dbb9639dc09f409749a74dd5c08dc2fb809
    arguments: 
     - /S
    type: exe
  version: 3.0.3

Slack:
  display_name: Slack
  check:
    appx:
      name: com.tinyspeck.slackdesktop
      version: 4.49.81.0
  installer:
    location: packages/apps/slack/Slack-4.49.81.0.msix
    hash: a1b2c3d4e5f6...
    type: msix
  uninstaller:
    type: msix
  version: 4.49.81.0
```
