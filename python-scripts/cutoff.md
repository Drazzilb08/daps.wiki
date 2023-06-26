<div align="center">

# Cutoff

</div>

## Description
This script will print a list of movies that are below the cutoff score for a given
cutoff custom format score.  It will also optionally tag the movies that are below the cutoff
score with a tag of your choosing.  This script is useful for finding movies that are below
the cutoff score that you may want to upgrade to a better quality.

 ## Config
 ```python
radarr_url = 'http://localhost:7878'
radarr_api = 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'

quality_profile = 'quality_profile_name'
cutoff_score = 1850
ignore_tags = ['tag1', 'tag2']
tagging = 'Yes'
requesting = 'Yes'
tracker_indexer = 'tracker/indexer_name'
release_group = 'release_group_name'

debug = False
dry_run = True
```

`radarr_url` is the url to your radarr instance.<br>
`radarr_api` is your radarr api key.<br>
`quality_profile` is the quality profile you want to check against.<br>
`cutoff_score` is the cutoff score you want to check against.<br>
`ignore_tags` is a list of tags you want to ignore.<br>
`tagging` is whether or not you want to tag the movies that are below the cutoff score.<br>
`requesting` is whether or not you want to request the movies that are below the cutoff score.<br>
`tracker_indexer` is the tracker/indexer you want to request the movies from.<br>
`release_group` is the release group you want to request the movies from.<br>
`debug` is whether or not you want to see debug logs.<br>
`dry_run` is whether or not you want to run the script without actually tagging/requesting anything.<br>


