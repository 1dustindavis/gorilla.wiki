# App Catalog (Pre-Release)

App Catalog is Gorilla's pre-release Windows UI app for on-demand software actions.

## Current scope

Current pre-release behavior:

* Lists optional installs from Gorilla service (`ListOptionalInstalls`).
* Supports install and remove actions for optional items.
* Streams and displays operation status updates.
* Uses cache-first startup, then refreshes from service.

## Requirements

* Windows device with Gorilla service installed/running.
* Matching UI app package from Gorilla releases:
  * `Gorilla.UI.App.SelfSigned.msix`
  * `Gorilla.UI.App.SelfSigned.cer`

## Install (self-signed test package)

Run in an elevated PowerShell prompt:

```powershell
Import-Certificate -FilePath .\Gorilla.UI.App.SelfSigned.cer -CertStoreLocation Cert:\LocalMachine\TrustedPeople
Add-AppxPackage -Path .\Gorilla.UI.App.SelfSigned.msix -ForceUpdateFromAnyVersion
```

## Notes

* The app display name is **App Catalog**.
* This UI is pre-release and protocol/details may change.
* If service is unavailable, the app can still show cached optional install data.
