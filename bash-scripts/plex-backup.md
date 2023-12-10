<div align="center">

# Plex Backup

</div>

## Description:
This script is designed to backup your Plex appdata directory. It can also send notifications via Discord webhook or Notifiarr.

The plex backup script is a modified version of this script
https://github.com/rcodehub/unraid-plex-script

## Example usage:
 1. Open a terminal and navigate to the directory where the script is located.
  2. Make the script executable:
    <br>`chmod +x script.sh`
  3. Run script with custom options:
    <br>`./backup.sh -s /path/to/source -d /path/to/destination -c -k 5 -u -w https://discord.com/api/webhooks/ -n "Backup Bot" -b ff00ff`

## Config:
```bash
# Note: All these variables can be overridden by using the command line arguments simply type `bash <script_name>.sh --help` for information on usage

#------------- DEFINE VARIABLES -------------#
source_dir='/path/to/plex'                      # Path to your plex appdata location
destination_dir='/path/to/plex/backup'          # Path to your backup folder
keep_essential=7                                # Options: (1-99) Number of essential backups to keep
full_backup=false                               # Options: (true/false) creation of entire Plex backup (true) or essential data only (false)
                                                    # true will significantly increase the amount of time and size to create a backup
                                                    # as all metadata (potentially hundreds of thousands of files) is included in the backup.
force_full_backup=7                             # Options: (1-99) Create a full backup every (#) number of days, in addition to regular essential data (0 to disable)
                                                    # this will create an essential backup and then a full backup separately
                                                    # this setting is ignored if full_backup = true
keep_full=2                                     # Options: (1-99) number of full backups to keep - these can be very large
compress=true                                   # Options: (true/false) Due to the size of full backups if you're using a full backup and would like to really compress your backups down as much as possible use 7Zip
dry_run=false                                   # Options: (true/false) Run script without actually making any back. Useful for testing.
quiet=false                                     # Options: (true/false) Run script without echoing actions.


#------------- DEFINE NOTIFICATION VARIABLES -------------#
# This section is not required
webhook=''                                      # Discord or Notifiarr webhook (Notifarr uses passthrough integration)
bar_color='e5a00d'                              # Requires 6-digit hex color

#------------- DEFINE DISCORD ONLY VARIABLES -------------#
bot_name='Notification Bot'                 # Name your bot (Only used if using Discord webhook)

#------------- DEFINE NOTIFIARR ONLY VARIABLES -------------#
channel='0'                                 # Required if using Notifiarr is your webhook

#------------- DEFINE UNRAID ONLY VARIABLES -------------#
unraid_notify=false                         # Use unRAID's built in notifications
```

## Arguments:
```
Options :
    -s    --source <dir>               : Source directory to backup"
    -d    --destination <dir>          : Destination directory to store backups"
    -F    --force-full <days>          : Number of days to wait before forcing a full backup"
    -f    --full-backup                : Perform full backup"
    -k    --keep-essential <num>       : Number of essential backups to keep"
    -K    --keep-full <num>            : Number of full backups to keep"
    -c    --compress                   : Compress backups using 7zip"
    -u    --unraid-notify              : Send notification to Unraid webGui"
    -q    --quiet                      : Quiet mode"
    -w    --webhook <url>              : Webhook url (Notifarr and Discord Supported)"
    -C    --channel <channel ID>       : Channel ID for discord noticiations (used with Notifiarr)"
    -b    --bar-color <hex>            : Discord bar color"
    -n    --bot-name <name>            : Discord bot name ("
    -r    --dry-run                    : Run script without backing up any fils (for testing)"
    -x    --config-file                : Set config file location, with config file if command arguments are used they will take precedence"
    -h    --help                       : Display this help and exit"
```

## Actions:
* This is a bash script for creating Plex Media Server backups 
* The backups are saved to a specified destination directory
* Has options for: 
  * Forcing a full backup every X number of days
  * Forcing a full backup every run
  * Determining how many days to keep "essential" backups
  * Determine how many days to keep "full" backup
  * Wheter or not to compress your backups using 7zip
  * If running on unRAID determine if you'd like to use their built in notificaiton system
  * Suppress script output (Useful if running on on a schedule)
  * Webhook support to send notifications to Discord either using Discord's webhook or Notifiarr's api
  * If using Notifiarr you can select what channel to post messages
  * Determine bar color of your Discord notification
  * If using Discord's webhook you can select the bot's name
  * Use a dry run to test things out without really backing anything up
  * Set location for your config file
* Includes error handling for invalid configurations
* Help function to display usage instructions
* Uses command line tool 7Zip for compression, and it checks if it's installed before running the script

## FAQ:
### Why don't you just backup Plex with the Appdata script?
Short answer: no reason.<br>
Long answer: Plex being the way it is has a lot of information that you might not deem necessary to backup but sometimes it would be nice to have. If you used the appdata backup script on a very large Plex instance (such as mines). You'd find your self with script that would take quite some time to finish. This is why I made a seperate Plex backup that could allow for a more refined approach to backing up Plex. <br>
The difference is this script allows for the seperation of an "Essential" back and a "Full" backup. 

### What's the difference between an Essential and Full backup?
* Essential: <br>
  * According to Plex the main data that should be backed up are the user databases and the preferences file.
  * https://support.plex.tv/articles/201539237-backing-up-plex-media-server-data/
  * I take it a step further and also backup the Plug-ins preferences. These files contain the settings for your plugins such as the Plex media scrapers, as well as any user installed plugins (WebTools, Trakt, etc).
  * User installed Plugins are NOT backed up, though. Any plugins would need to be reinstalled on a new instance of Plex but your configuration settings would be saved.
  * This script is based upon [rcodehub's](https://github.com/rcodehub/unraid-plex-script) script and this portion is taken from his page as the information is the same
* Full: 
  * Everything except for:
    * Cache directory
    * Codecs directory

### In the CLI I get Noticiations such as this:  file changed as we read it
* This means simply the file was being written to at the time of backing up. It is always best practice to have Plex turned off prior to running the script. 
* Please note that this is a limitation of tar and that if you do run against this, that the archive may not be 100% complete. 

### I'd like to have my full backups start on X day and I'm just starting out how can I achieve this?
* This is fairly simple to run full Backups say on Sunday every day.
* Let's say you're just starting out and haven't ran a full backup yet but today is Monday but you want to do a full backup this coming Sunday.
  1. In the same directory the script is located create a file called `last_plex_backup.tmp`
  2. Open that file up and put the date that the "last full backup was done." (ideally last Sunday's date) This is going to "Trick" the script to think it has already completed a full backup and start the next backup X days after that. The format you'll need to use is MM/DD/YY = 11/26/23 
  3. Set the script's config to force a full backup every 7 days and your next backup will be this coming Sunday.

### I keep getting No such file or directory for my backups in the logs?
Chances are you may be using a container/setup that isn't "standard" (LSIO comes to mind) make sure the directory you path for the /path/to/plex/ is the path that will contain `Plug-in Support` as a sub folder such as `/path/to/plex/Library` for LSIO containers.

