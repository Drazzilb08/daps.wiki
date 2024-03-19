# PMM Configuration File

So you ran DAPS `sync_gdrive` and `poster_renamerr` and the output is a bunch of posters matched to your setup. You now need to make sure PMM can see that directory and then configure your PMM config.yml so it applies those posters into your Plex libraries.

Below are a few clips of the PMM config.yml file that show the important settings you must pay attention to in order for posters to be correctly applied when PMM runs. This is **NOT** a complete config.yml for PMM.

Note: PMM config.yml is constantly evolving as the developer changes/adds/removes various settings. Always reference the **[PMM Wiki](https://metamanager.wiki/en/latest/)** for further information

```yaml
libraries:
  "Movies operations":
    library_name: "Movies"
    schedule: daily
    operations:
      assets_for_all: true

  "TV Shows operations":
    library_name: "TV Shows"
    schedule: daily
    operations:
      assets_for_all: true

settings:
  asset_directory: /assets
  asset_folders: true #setting MUST match what is set in DAPS config.yml see --> https://metamanager.wiki/en/latest/pmm/guides/assets/?h=#asset-folders-asset_folders-true
  asset_depth: 0
  create_asset_folders: false
  prioritize_assets: true
  run_order:
  - operations
  - metadata
  - collections
  - overlays
```
