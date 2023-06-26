<div align="center">

# Unmatched Assets

</div>
**WARNING**
> The way this script works is it first sorts everything w/in the assets_path into `collections`, `movies` and `series`. Sorting movies and collections are quite easy, series is the hard one, what makes a series a series, with respects to posters? Well, it's the addition of seasonal posters, without a seasonal poster it's just a movie. So, if you have a series that doesn't have a seasonal poster it will be sorted as a movie. This is the most common reason you won't see series title posters sorted correctly<br>

## Description
This script will check your media folders against your assets folder to see if there
are any folders that do not have a matching asset. It will also check your collections
against your assets folder to see if there are any collections that do not have a
matching asset. It will output the results to a file in the logs folder.

## Config
```yml
unmatched-assets:
  log_level: info
  asset_folders: false
  library_names:
    - list
    - of
    - libraries
  ignore_collections:
    - List
    - of
    - collections
    - you
    - want
    - to
    - ignore
  assets_path: /path/to/plex-meta-manager/assets
  media_paths:
    - /path/to/movies
    - /path/to/series
    - /path/to/anime
```

`log_level` is the level of logging you want to see.<br>
* Options are:
    * debug
    * info
    * warning
    * error
    * critical

`asset_folders` is used to create folders for each of your assets, this **MUST** be set the same as you have it set within Plex-Meta-Manager.<br>
`library_names` is the Plex libraries you want renamer to look for with regards to collections, this does not need to be all of your libraries.<br>
`ignore_collections` is a list of collections you want to ignore.<br>
`assets_path` This is the path to your assets directory for Plex-Meta-Manager.<br>
`media_paths` is a list of paths to your media libraries.<br>