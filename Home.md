<div align="center">

# Welcome to the userScripts' wiki

## Note: While in open beta links to script code

</div>

<div align="center">

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![GitHub issues](https://img.shields.io/github/issues/Drazzilb08/userScripts.svg)](https://github.com/Drazzilb08/userScripts/issues)
[![GitHub pull requests](https://img.shields.io/github/issues-pr/Drazzilb08/userScripts.svg)](https://github.com/Drazzilb08/userScripts/pulls)
[![GitHub stars](https://img.shields.io/github/stars/Drazzilb08/userScripts.svg)](https://github.com/Drazzilb08/userScripts/stargazers)
[![Python](https://img.shields.io/badge/python-3.8-blue.svg)](https://www.python.org/downloads/release/python-380/)
[![Bash](https://img.shields.io/badge/bash-5.0-green.svg)](https://www.gnu.org/software/bash/)

</div>

<div align="center">

This wiki page is for all the user scripts I've written.

</div>

## Special Thanks to

This grouping of scripts was made possible by the following people:
> [rcodehub's plex-backup-script](https://github.com/rcodehub/unraid-plex-script) <-- backup_plex is heavily based upon this
> 
> [MM2K Border Replacer](https://github.com/listentofaze/mm2k-border-replacer/tree/main)
> 
> [Stupifier's gdrive sync](https://discord.com/channels/492590071455940612/1124032073557086258/1126226814629576858)
> 
> [Sync Poster Process](https://github.com/MrZablah/SyncPosterProcess) <-- Thank you very much for inspiring me with this

## How to use this?

The recommended use of the script is to use the docker container provided in the [Docker Hub](https://hub.docker.com/r/drazzilb08/userscripts) or [GHCR](https://github.com/Drazzilb08/userScripts/pkgs/container/userscripts) and configure it as explained below, but you can also use the script directly.

## Installation

Installation can be done either locally or via docker. The docker installation is the recommended method as it's the easiest to maintain and update.

### Docker

[Docker Installation](https://github.com/Drazzilb08/userScripts/wiki/installation/install_docker.md)

### Local

[Local Installation](https://github.com/Drazzilb08/userScripts/wiki/installation/install_local.md)

## Configuration Files

[Configuration File](https://github.com/Drazzilb08/userScripts/wiki/config/configuration.md)

[Backup Appdata Configuration File](https://github.com/Drazzilb08/userScripts/wiki/config/appdata-backup_config.md)

<div align="center">

## List of scripts

| Script | Description |
| ------ | ----------- |
| [**`Appdata Backup`**](config/appdata-backup_config.md) | The configuration file to control how appdata backup is handled (Note: This will eventually be integrated into the main config.yml file) |
| [**`Plex Backup`**](https://github.com/Drazzilb08/userScripts/blob/master/scripts/backup-plex.sh) | A script to backup Essential or Full Plex Data |
| [**`Appdata Backup`**](https://github.com/Drazzilb08/userScripts/blob/master/scripts/backup-appdata/backup-appdata.sh) | A script to backup all docker appdata |
| [**`Backup Folder`**](https://github.com/Drazzilb08/userScripts/blob/master/scripts/backup-folder/backup-folder.sh) | A script to backup a specified folder |
| [**`jDuparr`**](https://github.com/Drazzilb08/userScripts/blob/master/scripts/misc-scripts/jduparr.sh) | A script to run jDupes with discord notification of completion |
| [**`nohl bash`**](https://github.com/Drazzilb08/userScripts/blob/master/scripts/misc-scripts/nohl_bash.sh) | A script to notify of non-hardlinked media files |
| [**`Config`**](https://github.com/Drazzilb08/userScripts/blob/master/modules/config.sample.yml) | Config file for most python scripts listed below |
| [**`Health Checkarr`**](https://github.com/Drazzilb08/userScripts/blob/master/modules/health_checkarr.py) | A script to remove movies/series from Radarr/Sonarr if they have been removed from TMDB/TVDB |
| [**`noHL`**](https://github.com/Drazzilb08/userScripts/blob/master/modules/nohl.py) | A script to monitor monitor your media directory for non-hard linked files, once a file without a hardWiki is found the script will ping Radarr/Sonarr to delete the season/episode or movie and then have Radarr/Sonarr attempt a redownload |

[]: # FILEPATH: /Users/drazzilb/Documents/GitHub/wiki/userScripts.wiki/Home.md

Installation can be done either locally or via docker. The docker installation is the recommended method as it's the easiest to maintain and update.

### Docker

[Docker Installation](https://github.com/Drazzilb08/userScripts/wiki/installation/install_docker)
| [**`Queinatorr`**](https://github.com/Drazzilb08/userScripts/blob/master/modules/queinatorr.py) | A script to monitor Radarr/Sonarr's download queue looking for specific key words and then moving those torrent files to a designated category. Further the script has a functionality to monitor a specific category per qBittorrent application for torrents that report `MissingFiles` then it will move those torrents to a designated category (Has known bugs - Still working through them)  |
| [**`Renameinatorr`**](https://github.com/Drazzilb08/userScripts/blob/master/modules/renameinatorr.py) | A script to ensure all media assets are properly named as per Radarr/Sonarr's specifications |
| [**`Renamer`**](https://github.com/Drazzilb08/userScripts/blob/master/modules/renamer.py) | A script to properly name poster assets downloaded from TPDB's site so that Plex-Meta-Manager can pick them up and update Plex |
| [**`Unmatched Assets`**](https://github.com/Drazzilb08/userScripts/blob/master/modules/unmatched-asset.py) | A script to scan your Plex-Meta-Manager's asset directory and bump that against your media directory to check what posters you're still missing and need to find/request |
| [**`Upgradinatorr`**](https://github.com/Drazzilb08/userScripts/blob/master/modules/upgradinatorr.py) | A script to ensure your media is upgraded as far as you can get it |
| [**`Sync Gdrive`**](https://github.com/Drazzilb08/userScripts/blob/master/modules/sync_gdrive.py) | A script to sync GoogleDrive posters to your local system |
| [**`Border Replacerr`**](https://github.com/Drazzilb08/userScripts/blob/master/modules/border_replacerr.py) | A script to replace the borders of your posters with a custom border color |

</div>

## Contributing

If you'd like to contribute to the scripts please feel free to submit a pull request. If you have any questions or issues please feel free to open an issue on the repo and I'll do my best to help you out.
*