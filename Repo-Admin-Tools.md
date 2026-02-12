# Repo Admin Tools

Gorilla includes repo admin arguments for maintaining catalog files from local package metadata.

## Commands

- `gorilla.exe -build` (or `-b`): scans `packages-info/*.yaml` and writes compiled catalog files to `catalogs/*.yaml`.
- `gorilla.exe -import <path>` (or `-i <path>`): reserved for future import workflow (currently returns "not implemented").

## Required Config for Admin Mode

For `-build` and `-import`, set `repo_path` to your local Gorilla repo root.

```yaml
repo_path: C:/path/to/gorilla-repo
```

If `repo_path` is omitted, Gorilla uses the current working directory.

## packages-info Format

Each file in `packages-info` should be YAML and include a `catalog` plus normal catalog item fields.

Example:

```yaml
item_name: GoogleChrome
catalog: base
display_name: Google Chrome
installer:
  type: nupkg
  location: packages/google-chrome/GoogleChrome.nupkg
  hash: <sha256>
check:
  registry:
    name: Google Chrome
    version: 1.2.3.4
version: 1.2.3.4
```

## Output Behavior

`-build` creates one file per catalog at:

- `<repo_path>/catalogs/<catalog>.yaml`

Item key selection order when building catalogs:
1. `item_name`
2. `display_name` with spaces removed
3. package-info filename (without extension)

Entries without `catalog` are skipped.

## Typical Workflow

1. Add/update package-info YAML files under `packages-info/`.
2. Run `gorilla.exe -build -config <path to config.yaml>`.
3. Review generated files in `catalogs/`.
4. Commit `packages-info/` and `catalogs/` changes to your repo.
