<img width="800" height="478" alt="image" src="https://github.com/user-attachments/assets/5defc532-6d4e-4961-8c90-3b4648e3c650" />

# App Catalog
App Catalog is Gorilla's pre-release Windows UI app for on-demand software actions.

## Current scope

Current pre-release behavior:

* Lists optional installs from Gorilla service (`ListOptionalInstalls`).
* Supports install for optional items (remove coming soon).
* Streams and displays operation status updates.
* Uses cache-first startup, then refreshes from service.

## Requirements

* Windows device with Gorilla service installed/running.
* Manifest with `optional_installs`.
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
* This UI is pre-release and protocol/details may change.
* The app relies on the Gorilla windows service.
