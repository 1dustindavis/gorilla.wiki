# Getting Started
To use Gorilla, you will need a basic web server and a Windows device(only tested on Win10 x64)

## On Your Web Server
Your web server will need to host at least one catalog, manifest, and package (example [catalog](https://github.com/1dustindavis/gorilla/blob/master/examples/example_catalog.yaml) [manifest](https://github.com/1dustindavis/gorilla/blob/master/examples/example_manifest.yaml)).

### Catalogs
A catalog contains details on all available packages. Catalogs are in yaml format with each package reperesented by the package name with a nested object containing the package details:

```yaml
---
GoogleChrome:
  display_name: Google Chrome
  installer_item_location: packages/google-chrome/GoogleChrome.68.0.3440.106.nupkg
  installer_item_hash: ce9c44417489d6c1f205422a4b9e8d5181d1ac24b6dcae3bd68ec315efdeb18b
  version: 68.0.3440.106

ColorPrinter:
  display_name: Color Printer
  installer_item_hash: a8b4ff8bc7d77036644c1ed04713c550550f180e08da786fbca784818b918dac
  installer_item_location: packages/colorprinter.1.0.nupkg
  version: 1.0
  dependencies: Canon-Drivers

CanonDrivers:
  display_name: Canon Printer Drivers
  installer_item_hash: ca784818b91850f180e08da786ac1ed04713c5a8b4ff8bc7d77036644dac505aec
  installer_item_location: packages/Canon-Drivers.1.0.nupkg
  version: 1.0

Chocolatey:
  display_name: Chocolatey
  install_check_path: C:\ProgramData\chocolatey\bin\choco.exe
  installer_item_location: packages/chocolatey/chocolateyInstall.ps1
  installer_item_hash: 38cf17a230dbe53efc49f63bbc9931296b5cea84f45ac6528ce60767fe370230
  version: 1.0

ChefClient:
  display_name: Chef Client
  install_check_script: |
    $latest = "14.3.37"
    $current = C:\opscode\chef\bin\chef-client.bat --version
    $current = $current.Split(" ")[1]
    $upToDate = [System.Version]$current -ge [System.Version]$latest
    If ($upToDate) {
      exit 1
    } Else {
      exit 0
    }
  installer_item_location: packages/chef-client/chef-client-14.3.37-1-x64.msi
  installer_item_hash: f5ef8c31898592824751ec2252fe317c0f667db25ac40452710c8ccf35a1b28d
  version: 14.3.37
  uninstall_method: msi

```

* `display_name` should be a human-readable name, and match the Display name of registry items.
* `install_check_path` is a path to a file that must exist for the item to be considered installed. If this option is not provided, Gorilla will default to using the registry.
* `install_check_script` is a PowerShell code block that will be executed to determine if the package should be installed. Any non-zero exit code will be considered installed. If this option is not provided, Gorilla will default to using the registry.
* `installer_item_hash` is required and should be a sha256 hash of the file located at `installer_item_location`.
* `installer_item_location` is required and should be the path to the package, relative to the `url` provided in the configuration file.
* `version` is compared to the currently installed version to determine if it needs to be installed.
* `dependencies` is an optional array of package names that should be installed before this package.

### Manifests
A manifest can include managed_installs, managed_uninstalls, managed_updates, or additional manifests. Manifests are in yaml format and must include the name of the manifest:

```yaml
---
name: example
managed_installs:
  - GoogleChrome
  - Slack
managed_uninstalls:
  - Firefox
managed_updates:
  - Jre8
included_manifests:
  - printers
  - internal
```

## On Your Windows Device
The Windows device will need a copy of the [Gorilla binary](https://github.com/1dustindavis/gorilla/releases/latest) and a configuration file ([example](https://github.com/1dustindavis/gorilla/blob/master/examples/example_config.yaml)). The configuration file should either be in the default location(`C:\ProgramData\gorilla\config.yaml`) or passed to the binary like this `--config C:\path\to\config.yaml`.

### Configuration
* `url` is the directory that includes all of the manifests.
* `manifest` is the manifest that is assigned to this machine.
* `cachepath` is Gorilla's working directory, and may store copies of manifests, catalogs, or packages. If `cachepath` is not provided, it will default to `%ProgramData%/gorilla/cache`

### Running Gorilla
Gorilla must run as an administrator. In production, it would probably be ran as a scheduled task or service, but for testing you can open a PowerShell or CMD window as an administrator and run `C:\path\to\gorilla.exe`. Logs are written to `C:\ProgramData\gorilla\gorilla.log`

* `-help` displays a help message with available arguments
* `-config C:\path\to\config.yaml` accepts a path to a configuration file
* `-verbose` will cause INFO level logs to print to stdout
* `-debug` will cause additional information to print to stdout and disk