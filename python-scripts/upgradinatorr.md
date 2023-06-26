<div align="center">

# Upgradinatorr

</div>

**WARNING**
> This script can be dangerious to your Tracker/Indexer PLEASE USE WITH CAUTION

## Description
This script is designed to keep your media in sync with your Radarr/Sonarr's Custom Formats/Scoring.

This script is a python port of [Upgradinator](https://github.com/angrycuban13/Just-A-Bunch-Of-Starr-Scripts/tree/main/Upgradinatorr) Thanks again Cuban

## Config
```yml
upgradinatorr:
  log_level: info
  dry_run: false
  radarr:
  - name: radarr_1
    count: 5
    monitored: true
    status: released
    tag_name: checked
    unattended: true
    reset: false
  sonarr:
  - name: sonarr_1
    count: 1
    monitored: true
    status: all
    tag_name: checked
    unattended: true
    reset: false
  - name: sonarr_2
    count: 1
    monitored: true
    status: all
    tag_name: checked
    unattended: true
    reset: false
```


The Upgradinatorr config is used to define which instances of Radarr/Sonarr you want to run the script against. The name for each Instance must match any name you use in the global config.<br>
`log_level` is the level of logging you want to see.<br>
* Options are:
    * debug
    * info
    * warning
    * error
    * critical

`dry_run` is whether or not you want to run the script without actually upgrading anything.<br>
`Count` is the number of movies/series you want to upgrade per pass.<br>
`Monitored` is whether or not you want to upgrade monitored movies/series.<br>
`Status` is the status of the movies/series you want to upgrade.<br>
* Options are:
    * Sonarr:
        * all
        * continuing
        * ended
        * upcoming
    * Radarr:
        * all
        * inCinemas
        * released
        * tba
        * upcoming

`tag_name` is the tag you want to add to the movie/series after it has been upgraded.<br>
`unattended` is whether or not you want to run the script unattended.<br>
> Note: When running unattended when the script has tagged all movies/series it will untag all movies/series and start again.

`reset` is whether or not you want to reset the script (This is used for testing or if your partially through your list and want to start again).<br>