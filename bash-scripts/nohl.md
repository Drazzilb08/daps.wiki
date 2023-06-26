<div align="center">

# noHL

</div>

## Description:
  This script is designed to search for hardlinks in a directory and save the results to a log file. It can also send notifications via Discord webhook.

## Example Usage:
  1. Open a terminal and navigate to the directory where the script is located.
  2. Make the script executable:
    <br>`chmod +x script.sh`
  3. Run the script with default options:
    <br>`./nohl.sh`
  4. Run the script with custom options:
    <br>`./nohl.sh --webhook <webhook>  --bot-name "Custom Bot Name" --bar-color "16776960" --webhook`

## Arguments:
```bash
Options:
 -w    --webhook         : Use webhook notifications (currently discord is the only one accepted) for backup status (default: false)
 -b    --bot-name        : Set the bot name for notifications (default: Notification Bot)
 -b    --bar-color       : Set the bar color for notifications supports Hex or Decimal colors (default: 16776960)
 -h    --help            : Show this help message
 ```

 ## Actions:
 * Defines variables for the source directory, log file, files to include in the search, Discord webhook URL, Discord bar color, and Discord bot name
* Provides command line options to set the bot name, Discord embed bar color, use Discord notifications, and display help
* Converts hex color codes to decimal
* Parses command line arguments to update the values of the variables
* Checks for proper configuration of the source directory, log file directory and existence of the log file before each run
* Search for hardlinks in the source directory and saves the results to the log file
* The script prompts the user to enter a webhook URL if the variable is empty, and updates the value of the webhook variable in the script file itself