<div align="center">

# Welcome to the userScripts wiki!
</div>

<br>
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


<div align="center">

| Script | Description | Wiki page |
| :------: | ----- | :--------: |
| | [Bash Scripts](bash-scripts/bash-scripts.md) ||
| [**`Plex Backup`**](https://github.com/Drazzilb08/userScripts/blob/master/bash-scripts/backup-plex/backup-plex.sh) | A script to backup Essential or Full Plex Data | [**`Link`**](bash-scripts/plex-backup.md)
| [**`Appdata Backup`**](https://github.com/Drazzilb08/userScripts/blob/master/bash-scripts/backup-appdata/backup-appdata.sh) | A script to backup all docker appdata | [**`Link`**](bash-scripts/appdata-backup.md)
| [**`Backup Folder`**](https://github.com/Drazzilb08/userScripts/blob/master/bash-scripts/backup-folder/backup-folder.sh) | A script to backup a specified folder | [**`Link`**](bash-scripts/backup-folder.md) |
| [**`jDuparr`**](https://github.com/Drazzilb08/userScripts/blob/master/bash-scripts/misc-scripts/jduparr.sh) | A script to run jDupes with discord notification of completion | [**`Link`**](bash-scripts/jduparr.md) |
| [**`noHL`**](https://github.com/Drazzilb08/userScripts/blob/master/bash-scripts/misc-scripts/noHL.sh) | A script to notify of non-hardlinked media files | [**`Link`**](bash-scripts/nohl.md) |
| | [Python Scripts](python-scripts/python-scripts.md) ||
| [**`Config`**](https://github.com/Drazzilb08/userScripts/blob/master/python-scripts/config.sample.yml) | Config file for most python scripts listed below | [**`Link`**](python-scripts/config.md) |
| [**`Cutoff`**](https://github.com/Drazzilb08/userScripts/blob/master/python-scripts/cutoff.py) | A script to add cut off unmet tags to Sonarr/Radarr | [**`Link`**](python-scripts/cutoff.md) |
| [**`Movie Deletarr`**](https://github.com/Drazzilb08/userScripts/blob/master/python-scripts/movie-deletarr.py) | A script to remove movies/series from Radarr/Sonarr if they have been removed from TMDB/TVDB | [**`Link`**](python-scripts/movie-deletarr.md) |
| [**`noHL`**](https://github.com/Drazzilb08/userScripts/blob/master/python-scripts/nohl.py) | A script to monitor monitor your media directory for non-hardlinked files, once a file without a hardlink is found the script will ping Radarr/Sonarr to delete the season/episode or movie and then have Radarr/Sonarr attempt a redownload | [**`Link`**](python-scripts/nohl.md) |
| [**`Queinatorr`**](https://github.com/Drazzilb08/userScripts/blob/master/python-scripts/queinatorr.py) | A script to monitor Radarr/Sonarr's download queue looking for specific key words and then moving those torrent files to a designated category. Further the script has a functionality to monitor a specific category per qBittorrent applicaiton for torrents that report `MissingFiles` then it will move those torrents to a designated category  | [**`Link`**](python-scripts/queinatorr.md) |
| [**`Renameinatorr`**](https://github.com/Drazzilb08/userScripts/blob/master/python-scripts/renameinatorr.py) | A script to ensure all media assets are properly named as per Radarr/Sonarr's specifications | [**`Link`**](python-scripts/renameinatorr.md) |
| [**`Renamer`**](https://github.com/Drazzilb08/userScripts/blob/master/python-scripts/renamer.py) | A script to properly name poster assets downloaded from TPDB's site so that Plex-Meta-Manager can pick them up and update Plex | [**`Link`**](python-scripts/renamer.md) |
| [**`Unmatched Assets`**](https://github.com/Drazzilb08/userScripts/blob/master/python-scripts/unmatched-asset.py) | A script to scan your Plex-Meta-Manager's asset directory and bump that against your media directory to check what posters you're still missing and need to find/request | [**`Link`**](python-scripts/unmatched-asset.md) |
| [**`Upgradinatorr`**](https://github.com/Drazzilb08/userScripts/blob/master/python-scripts/upgradinatorr.py) | A script to ensure your media is upgraded as far as you can get it | [**`Link`**](python-scripts/upgradinatorr.md) |
| | [Browser Scripts](browser-scripts/browser-scripts.md) ||
| [**`addUserScript`**](https://github.com/Drazzilb08/userScripts/blob/master/browser-scripts/tpdb.js) | A script to help reduce the tedium of downloading a lot of posters from TPDB | [**`Link`**](browser-scripts/tpdb.md) |

</div>

## Installation
Due to the way I've written most of scripts, you'll need to clone the entire repo to your local machine. <br>
```
cd /path/to/your/scripts/folder
git clone https://github.com/Drazzilb08/userScripts.git 
```

## Usage:
For usage instructions please see the wiki page for the script you're interested in.

## Contributing
If you'd like to contribute to the scripts please feel free to submit a pull request. If you have any questions or issues please feel free to open an issue on the repo and I'll do my best to help you out.



