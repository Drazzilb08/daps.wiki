<div align="center">

# Renameinatorr

</div>

## Description
This script will rename all series in Sonarr/Radarr to match the naming scheme of the
Naming Convention within Radarr/Sonarr. It will also add a tag to the series so that it can be easily
identified as having been renamed.


## Config
```yml
renameinatorr:
  log_level: info
  dry_run: true
  radarr:
  - name: radarr_1
    count: 5
    tag_name: renamed
    unattended: true
    reset: false
  sonarr:
  - name: sonarr_1
    count: 5
    tag_name: renamed
    unattended: true
    reset: false
  - name: sonarr_2
    count: 1
    tag_name: renamed
    unattended: true
    reset: false
```

The Renameinatorr config is used to define which instances of Radarr/Sonarr you want to run the script against. The name for each Instance must match any name you use in the global config.<br>
`log_level` is the level of logging you want to see.<br>
* Options are:
    * debug
    * info
    * warning
    * error
    * critical

`dry_run` is whether or not you want to run the script without actually renaming anything.<br>
`count` is the number of movies/series you want to rename per pass.<br>
`tag_name` is the tag you want to add to the movie/series after it has been renamed.<br>
`unattended` is whether or not you want to run the script unattended.<br>
> Note: When running unattended when the script has tagged all movies/series it will untag all movies/series and start again.

`reset` is whether or not you want to reset the script (This is used for testing or if your partially through your list and want to start again).<br>