A manifest can include managed_installs, managed_uninstalls, managed_updates, or additional manifests. Catalogs can also be assigned via manifests.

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
included_manifests:
  - printers
  - internal
catalogs:
  - production
```
