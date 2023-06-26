<div align="center">

# Queinatorr

</div>

## Description
This script will move torrents from one category to another in qBittorrent based on
the title of the torrent. This is useful for moving torrents from a category that are stuck 
in a queue due to a missing file or not being an upgrade for existing episode file(s).

## Config
```yml
queinatorr:
  log_level: debug
  dry_run: true
  qbittorrent:
  - name: qbittorrent_1
    starr_app: 
      - radarr_1
    move_category: 
      radarr_1: completed-movies
  - name: qbittorrent_2
    starr_app: 
      - sonarr_1
      - sonarr_2
    move_category: 
      sonarr_1: completed-series
      sonarr_2: completed-anime
    move_missing:
      sonarr_1: series
      sonarr_2: anime
```

`log_level` is the level of logging you want to see.<br>
* Options are:
    * debug
    * info
    * warning
    * error
    * critical

`dry_run` is whether or not you want to run the script without actually renaming anything.<br>
`qbittorrent` is the list of qBittorrent instances you want to use.<br>
- `name` is the name of the qBittorrent instance, this must match the name you have set in the global config.<br>
- `starr_app` is the list of Radarr/Sonarr instances you want to use.<br>
> Note: You can have multiple StaRR apps per qBittorrent instance, however, would have to list them on a seperate name

- `move_category` This is the category you wish to move torrents to from where Sonarr/Radarr reports the locaiton as.<br>
- `move_missing` This action has no interaction with Sonarr/Radarr this is simply a way to move files that are missing from the location Sonarr/Radarr reports. The category of `move_category` will be used to despoit the torrent that is reporting as missing files. The typical reason that I've found this to be an issue is mainly due to some strange interaction with Radarr/Sonarr and [Cross-Seed](https://github.com/cross-seed/cross-seed).<br>