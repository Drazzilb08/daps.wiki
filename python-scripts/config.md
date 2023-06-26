<div align="center">

# Python Scripts Config File

</div>

## Global Config
```yml
global:
  radarr:
    - name: radarr_1
        url: http://localhost:7878
        api: your_api_key
  sonarr:
    - name: sonarr_1
        url: http://localhost:8989
        api: your_api_key
    - name: sonarr_2
        url: http://localhost:8990
        api: your_api_key
  plex:
  - name: plex
    url: http://localhost:32400
    api: your_token
  qbittorrent:
  - name: qbittorrent_1
    url: http://localhost:8080
    username: username
    password: password
  - name: qbittorrent_2
    url: http://localhost:8081
    username: username
    password: password
```
The global config settings are to define any/all instances of Radarr/Sonarr/Plex/qBittorrent you are currently running Above you'll see multiple Sonarr instances as well as multiple qBittorrent instances, This is my current setup however you can have different combinations of each.
The name for each Instance must match any name you use in the individual script configs.

