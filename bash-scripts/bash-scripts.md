<div align="center">

# Bash Scripts
</div>

## Current list of scripts:
- [Appdata Backup](/bash-scripts/appdata-backup.md)
- [Folder Backup](/bash-scripts/folder-backup.md)
- [jDuparr](/bash-scripts/jduparr.md)
- [noHL](/bash-scripts/nohl.md)
- [Plex Backup](/bash-scripts/plex-backup.md)

## Installation

These scripts were designed to work on unRAID, however there shouldn't be any reason it wouldn't work on any Unix based system. <br>
However, on unRAID simply ensure you have `UserScripts` installed from the appstore > navigate to the `UserScripts` location within `Settings`> create a new script and then set your cron interval.

> Note: Most backup scripts use 7Zip for compression <br>
> If you'd like to use 7Zip you'll need to download it using NerdTools, which is also in the appstore
>
Also jq is a requirement for discord notifications. If you don't have it installed:
```
sudo apt-get update
sudo apt-get install jq
```

## Usage

1. Open a terminal and navigate to the directory where the script is located.
2. Make the script executable:
   <br>`chmod +x script.sh`
   *  Note: Some scripts have additional arguments that can be passed to them. To see what arguments are available run:
      <br>`./script.sh -h` or `./script.sh --help`
4. Run script

## Discord Integration

If you'd like to use the discord integration you'll need to create a webhook for your server. <br>

1. Open Discord and navigate to the server you'd like to use
2. Open the server settings
3. Select `Integrations`
4. Select 'View Webhooks`
5. Select `New Webhook`
6. Select the drop down button for the newly created webhook and select `Copy Webhook URL`
