A manifest can include `managed_installs`, `managed_uninstalls`, `managed_updates`, `optional_installs`, `included_manifests`, or `catalogs`.

Manifests are in yaml format and must include the name of the manifest:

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
optional_installs:
  - VLC
  - Slack
included_manifests:
  - printers
  - internal
catalogs:
  - production
```

* `managed_installs` is an array of items that should be installed if they are not already installed *or* up-to-date.
* `managed_uninstalls` is an array of items that should be **un**installed.
* `managed_updates` is an array of items that should be installed *only* if they are already installed, but not up-to-date.
* `optional_installs` is an array of items that are made available for on-demand install/remove via service commands and App Catalog UI.
* `included_manifests` is an array of additional manifests that should be processed (in order) after this one.
* `catalogs` is an array of [catalogs](https://github.com/1dustindavis/gorilla/wiki/Catalogs) that will be used (in order) to determine how to install software

Notes on `optional_installs`:

* Items are merged from all processed manifests (including included and local manifests), deduplicated, and sorted.
* These items are returned by `-S ListOptionalInstalls`.
* Optional install actions can be triggered with:
  * `-S InstallItem:<itemName>`
  * `-S RemoveItem:<itemName>`
