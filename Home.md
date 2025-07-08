<div align="center">

# Welcome to the DAPS Wiki

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![GitHub issues](https://img.shields.io/github/issues/Drazzilb08/daps.svg)](https://github.com/Drazzilb08/daps/issues)
[![GitHub pull requests](https://img.shields.io/github/issues-pr/Drazzilb08/daps.svg)](https://github.com/Drazzilb08/daps/pulls)
[![GitHub stars](https://img.shields.io/github/stars/Drazzilb08/daps.svg)](https://github.com/Drazzilb08/daps/stargazers)
[![Python](https://img.shields.io/badge/python-3.8-blue.svg)](https://www.python.org/downloads/release/python-380/)
[![Bash](https://img.shields.io/badge/bash-5.0-green.svg)](https://www.gnu.org/software/bash/)

</div>

---

<div align="center">

**DAPS** — Drazzilb's Arr/PMM Scripts —  
A suite of tools for managing your media assets, automation, Kometa workflows, and more.

</div>

---

## ⭐ Special Thanks

This project would not exist without the open source community and insparation from repositories such as:

- [MM2K Border Replacer](https://github.com/listentofaze/mm2k-border-replacer/tree/main)
- [Stupifier's gdrive sync](https://discord.com/channels/492590071455940612/1124032073557086258/1126226814629576858)
- [Sync Poster Process](https://github.com/MrZablah/SyncPosterProcess) — inspiration for several asset-handling routines.

---

## 🚀 Getting Started

The **recommended** way to use DAPS is via [Docker](https://github.com/Drazzilb08/daps/wiki/install_docker), but you can also run scripts locally if you prefer.

- **[Docker Installation](https://github.com/Drazzilb08/daps/wiki/install_docker)**
- **[Local Installation](https://github.com/Drazzilb08/daps/wiki/install_local)**

Once installed, configure DAPS using the [Web UI](http://localhost:8000) or check the [Configuration Guide](https://github.com/Drazzilb08/daps/wiki/configuration) for advanced/edge cases.

---

## 🛠️ Modules

| Script            | Description                                                                                   |
|-------------------|----------------------------------------------------------------------------------------------|
| [`poster_renamerr`](https://github.com/Drazzilb08/daps/blob/dev/modules/poster_renamerr.py)   | Rename posters for Kometa/Plex.                            |
| [`poster_cleanarr`](https://github.com/Drazzilb08/daps/blob/dev/modules/poster_cleanarr.py)   | Cleans up posters that no longer have a media item associated with it.               |
| [`border_replacerr`](https://github.com/Drazzilb08/daps/blob/dev/modules/border_replacerr.py) | Adds or changes poster borders (theme/holiday/color, etc).                 |
| [`unmatched_assets`](https://github.com/Drazzilb08/daps/blob/dev/modules/unmatched_assets.py) | Scans for missing posters/assets.                              |
| [`health_checkarr`](https://github.com/Drazzilb08/daps/blob/dev/modules/health_checkarr.py)   | Removes media from Radarr/Sonarr if deleted from TMDB/TVDB.                |
| [`labelarr`](https://github.com/Drazzilb08/daps/blob/dev/modules/labelarr.py)                 | Syncs labels/tags from Radarr/Sonarr -> Plex                           |
| [`upgradinatorr`](https://github.com/Drazzilb08/daps/blob/dev/modules/upgradinatorr.py)       | Triggers an automatic search through Radarr/Sonarr on a regular basis to ensure everything is at maximum CF score           |
| [`renameinatorr`](https://github.com/Drazzilb08/daps/blob/dev/modules/renameinatorr.py)       | Triggers a rename operation through Radarr/Sonarr                        |
| [`noHL`](https://github.com/Drazzilb08/daps/blob/dev/modules/nohl.py)                         | Monitors for non-hardlinked files and triggers replacement (if set).         |
| [`jduparr`](https://github.com/Drazzilb08/daps/blob/dev/scripts/jduparr.sh)                   | Runs jDupes with Discord notifications on completion.                       |
| [`Sync Gdrive`](https://github.com/Drazzilb08/daps/blob/dev/modules/sync_gdrive.py)           | Syncs Google Drive posters locally.                                         |

---

## 🖼️ Want to Create and Share Your Own Posters?

We love new contributions! If you want your posters included, read the  
[How to Create Posters in MusikMann2000 Style](https://github.com/Drazzilb08/daps/wiki/how-to-create-posters-the-right-way)  
guide to ensure quality and compatibility.

---

## 🤝 Contributing

PRs and issues welcome!  
If you have ideas, bug reports, or want to help, just [open an issue](https://github.com/Drazzilb08/daps/issues) or [submit a pull request](https://github.com/Drazzilb08/daps/pulls).

---

<div align="center" style="font-size:1.15em;">
Thank you for being part of the DAPS community!  
</div>
