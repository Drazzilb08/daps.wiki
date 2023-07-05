<div align="center">

# Nohl

</div>

** WARNING**
> This script can be dangerious to your Tracker/Indexer PLEASE USE WITH CAUTION. There is a safety feature of this script to try to prevent abuse of the Tracker/Indexers but it is not fool proof. Please use with caution.<br>

> Note: I do not personally recommend this script to be ran with Anime. Mainly the way that anime typically has multiple parts to one season.

## Description

Description: NoHL is a script that will search your media directories for files that are not hardlinked. Once it has found a file that is not hardlinked it will ping Radarr/Sonarr to delete either the Movie for Radarr and Season or Episode for Sonarr. It decides season or episode based upon if the series has completely aired. If all episodes have aired it will delete the season, if not it will delete the episode. Once the file has been deleted it will then search for the file again, if it is still there it will then delete the file and log the file to a file called `nohl.log`.<br>

## Config

```yml
nohl:
  dry_run: true
  log_level: debug
  maximum_searches: 8
  radarr:
    - name: radarr_1
      paths: 
        - /Users//Downloads/media/movies
      exclude_profiles:
      include_profiles:
        - Any
  sonarr:
    - name: sonarr_1
      paths: /Users//Desktop/media/series
      exclude_profiles:
      include_profiles:
        - HD-1080p
      exclude_series:
        - Sunny Bunnies
    - name: sonarr_2
      paths:
        - /Users//Desktop/series_anime
      exclude_profiles:
      include_profiles:
        - HD-1080p
      exclude_series:
```

** WARNING**
> This script can be dangerious to your Tracker/Indexer PLEASE USE WITH CAUTION. There is a safety feature of this script to try to prevent abuse of the Tracker/Indexers but it is not fool proof. Please use with caution.<br>

Description: NoHL is a script that will search your media directories for files that are not hardlinked. Once it has found a file that is not hardlinked it will ping Radarr/Sonarr to delete either the Movie for Radarr and Season or Episode for Sonarr. It decides season or episode based upon if the series has completely aired. If all episodes have aired it will delete the season, if not it will delete the episode. Once the file has been deleted it will then search for the file again, if it is still there it will then delete the file and log the file to a file called `nohl.log`.<br>

`dry_run` is whether or not you want to run the script without actually renaming anything.<br>
`log_level` is the level of logging you want to see.<br>
* Options are:
    * debug
    * info
    * warning
    * error
    * critical

> NoHL is controled through either including/excluding profiles or by simply monitoring/unmonitoring Movies/Shows/Seasons in Radarr/Sonarr.<br>

`maximum_searches` is the maximum number of searches you want to perform for each movie/series.<br>
`radarr` is the list of Radarr instances you want to use.<br>
- `name` is the name of the Radarr instance, this must match the name you have set in the global config.<br>
- `paths` is the path to the media library you want to search.<br>
- `exclude_profiles` is a list of profiles you want to exclude from the search.<br>
- `include_profiles` is a list of profiles you want to include in the search.<br>
> Note: Pofile names must be exactly the same as listed in Radarr.<br>

`sonarr` is the list of Sonarr instances you want to use.<br>
- `name` is the name of the Sonarr instance, this must match the name you have set in the global config.<br>
- `paths` is the path to the media library you want to search.<br>
- `exclude_profiles` is a list of profiles you want to exclude from the search.<br>
- `include_profiles` is a list of profiles you want to include in the search.<br>
> Note: Pofile names must be exactly the same as listed in Sonarr.<br>
- `exclude_series` Sonarr Only: is a list of series you want to exclude from the search.<br>
> Note: This is useful if you'd like to keep a show monitored but do not want noHL to search for it.<br>