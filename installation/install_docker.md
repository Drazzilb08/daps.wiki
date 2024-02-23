# Docker Installation

## Docker via Docker Hub

```bash
docker run -d \
  --name=userscripts \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Europe/London \
  -v /path/to/config:/config \
  -v /path/to/plex-meta-manager/assets/:/pmm \
  -v /path/to/posters:/posters \
  -v /path/to/appdata:/appdata \
  -v /path/to/media:/media \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /path/to/backups:/backup \
  --restart unless-stopped \
  drazzilb08/userscripts
```

## Docker Compose

Compatible with docker-compose v2 schemas.

```yaml
---
version: "2.1"
services:
  userscripts:
    image: drazzilb08/userscripts
    container_name: userscripts
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
    volumes:
      - /path/to/config:/config
      - /path/to/plex-meta-manager/assets/:/pmm
      - /path/to/posters:/posters
      - /path/to/appdata:/appdata
      - /path/to/media:/media
      - /var/run/docker.sock:/var/run/docker.sock
      - /path/to/backups:/backup
    restart: unless-stopped
```

## Docker via GHCR

```bash
docker run -d \
  --name=userscripts \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Europe/London \
  -v /path/to/config:/config \
  -v /path/to/plex-meta-manager/assets/:/pmm \
  -v /path/to/posters:/posters \
  -v /path/to/appdata:/appdata \
  -v /path/to/media:/media \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /path/to/backups:/backup \
  --restart unless-stopped \
  ghcr.io/drazzilb08/userscripts
```

## Docker Compose

Compatible with docker-compose v2 schemas.

```yaml
---
version: "2.1"
services:
  userscripts:
    image: ghcr.io/drazzilb08/userscripts
    container_name: userscripts
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
    volumes:
      - /path/to/config:/config
      - /path/to/plex-meta-manager/assets/:/pmm
      - /path/to/posters:/posters
      - /path/to/appdata:/appdata
      - /path/to/media:/media
      - /var/run/docker.sock:/var/run/docker.sock
      - /path/to/backups:/backup
    restart: unless-stopped
```

## Parameters

Container images are configured using parameters passed at runtime (such as those above).

|         Parameter         | Function                                                                                                       |
|:-------------------------:|----------------------------------------------------------------------------------------------------------------|
|      `-e PUID=1000`       | for UserID                                                                         |
|       `-e PGID=1000`        | for GroupID                                                                       |
| `-e TZ=America/Monterrey` | specify a timezone to use, see this [list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List). |
|       `-v /config`        | where the config.yml file will be                                                                              |
|        `-v /posters`         | Path to posters              |
|       `-v /pmm`           | Path to Plex-Meta-Manager's assets directory                                                                   |
|       `-v /appdata`       | Path to your docker appdata directory (Used for backing up appdata)                                                                          |
|       `-v /media`         | Path to your media directory (used to check for noHL conditions)                                                                          |
|       `-v /backup`        | Path to your backup directory (used to store backups)                                                          |
|       `-v /var/run/docker.sock` | Path to your docker socket (used to start/stop containers for backing up purposes)                                                          |
