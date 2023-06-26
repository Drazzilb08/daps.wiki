<div align="center">

# Renamer

</div>

**WARNING**
> The way this script works is it first sorts everything w/in the assets_path into `collections`, `movies` and `series`. Sorting movies and collections are quite easy, series is the hard one, what makes a series a series, with respects to posters? Well, it's the addition of seasonal posters, without a seasonal poster it's just a movie. So, if you have a series that doesn't have a seasonal poster it will be sorted as a movie. This is the most common reason you won't see series title posters sorted correctly<br>

## Description
There is a limitation to how this script works with regards to it matching series assets the 
main series poster requires seasonal posters to be present. If you have a series that does 
not have a seasonal poster then it will not match the series poster.

## Config
```yml
renamer:
  log_level: info
  dry_run: false
  asset_folders: false
  action_type: copy
  print_only_renames: false
  library_names:
    - Movies
    - Anime Movies
  source_dir: /mnt/user/posters/assets/
  destination_dir: /mnt/user/appdata/plex-meta-manager/assets/ 
  movies_threshold: 96
  series_threshold: 96
  collection_threshold: 99
  radarr:
    - name: radarr_1
  sonarr:
    - name: sonarr_1
    - name: sonarr_2
```

The Renamer config is used to define which instances of Radarr/Sonarr you want to run the script against. The name for each Instance must match any name you use in the global config.<br>
`log_level` is the level of logging you want to see.<br>
* Options are:
    * debug
    * info
    * warning
    * error
    * critical

`dry_run` is whether or not you want to run the script without actually renaming anything.<br>
`asset_folders` is used to create folders for each of your assets, this **MUST** be set the same as you have it set within Plex-Meta-Manager.<br>
`action_type` is the action you want to take.<br>
* Options are:
    * copy
    * move
    * hardlink

`print_only_renames` is whether or not you want to print the renames to the log file.<br>
`library_names` is the Plex libraries you want renamer to look for with regards to collections, this does not need to be all of your libraries.<br>
`source_dir` is the directory where your ingest assets are being placed (ideally downloaded from sites like [ThePosterDB](https://theposterdb.com/)).<br>
destination_dir is the directory where you want your assets to be placed, this is ideally your assets directory for Plex-Meta-Manager.<br>

> Thresholds: The defaults here are set to what I've found to be the best thresholds for my libraries, you may need to >adjust these to suit your libraries. If you do so please be careful as false positives can occur.<br>

`movies_threshold` is the threshold for movies, if the movie is below this threshold it will be ignored.<br>
`series_threshold` is the threshold for series, if the series is below this threshold it will be ignored.<br>
`collection_threshold` is the threshold for collections, if the collection is below this threshold it will be ignored.<br>

Radarr/Sonarr define the Radarr/Sonarr instances you'd like to use for matching, note it is possible to use multiple instances of each, but shouldn't use two instances if they have the same content w/in them as this is redundant.<br>