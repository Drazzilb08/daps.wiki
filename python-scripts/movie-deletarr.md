<div align="center">

# Movie Deletarr

</div>

## Description
This script will delete movies and shows from Radarr and Sonarr based on the if they show
up in the health check. This is useful for removing movies and shows that have been removed
from TMDB or TVDB.

## Config

```yml
movie-deletarr:
  log_level: debug
  dry_run: true
```

`log_level` is the level of logging you want to see.<br>
* Options are:
    * debug
    * info
    * warning
    * error
    * critical