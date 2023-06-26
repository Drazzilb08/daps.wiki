<div align="center">

# jDuparr

</div>

## Description:
  This script is designed to run jdupes on a directory and save the results to a log file. It can also send notifications via Discord webhook upon completion.

## Example Usage:
  1. Open a terminal and navigate to the directory where the script is located.
  2. Make the script executable:
    <br>`chmod +x script.sh`
  3. Run the script with default options:
    <br>`./jduparr.sh`
  4. Run the script with custom options:
    <br>`./jduparr.sh --webhook <webhook> --bot-name "Custom Bot Name" --bar-color "16776960" --use-discord`

## Arguments:
```bash
Options:
 -w    --webhook         : Use webhook notifications (currently discord is the only one accepted) for backup status (default: false)
 -b    --bot-name        : Set the bot name for notifications (default: Notification Bot)
 -b    --bar-color       : Set the bar color for notifications supports Hex or Decimal colors (default: 16776960)
 -h    --help            : Show this help message
 ```

 ## Actions:
* The script uses the jdupes command to monitor a media directory for media that isn't hardlinked.
* The script includes options to integrate with Discord by sending notifications.
* The script includes a help option to display usage instructions.
* The script includes functions for:
  * checking for running script
  * converting hex to decimal
  * displaying help
  * checking configuration
  * finding duplicates
  * calculating runtime.
* The script also checks for the existence of the directories, which is a good practice.
* The script also allows for more granular control when running the script by including additional directories
* The script also prompts the user to enter their discord webhook if it's not set.