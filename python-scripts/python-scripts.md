<div align="center">

# Python Scripts
</div>

## Current list of scripts:
- [Cutoff](https://github.com/Drazzilb08/userScripts/wiki/cutoff)
- [Movie Deletarr](https://github.com/Drazzilb08/userScripts/wiki/movie-deletarr)
- [noHL](https://github.com/Drazzilb08/userScripts/wiki/nohl)
- [Queinatorr](https://github.com/Drazzilb08/userScripts/wiki/queinatorr)
- [Renameinatorr](https://github.com/Drazzilb08/userScripts/wiki/renameinatorr)
- [Renamer](https://github.com/Drazzilb08/userScripts/wiki/renamer)
- [Unmatched Assets](https://github.com/Drazzilb08/userScripts/wiki/unmatched-assets)
- [Upgradinatorr](https://github.com/Drazzilb08/userScripts/wiki/upgradinatorr)

## Installation
If you've already clone the repo to your local system you can skip this step. If not, you can clone the repo by running the following command in your terminal:
```bash
cd /path/to/your/scripts/folder
git clone https://github.com/Drazzilb08/userScripts.git
```
For optimal setup it would be best to create a virtual enviroment for the scripts to run in. This will help to keep the dependencies for the scripts separate from the rest of your system. To create a virtual enviroment run the following command in your terminal:


```bash
cd /path/to/your/scripts/folder/userScripts
python3 -m venv venv
```

Next you'll need to install the requirements
```bash
cd /path/to/your/scripts/folder/userScripts/
source venv/bin/activate
cd /path/to/your/scripts/folder/userScripts/python-scripts/
pip install -r requirements.txt
```

## Usage
To run any of the scripts you'll need to activate the virtual enviroment you created earlier. To do this run the following command in your terminal:
```bash
cd /path/to/your/scripts/folder/userScripts
source venv/bin/activate
python3 /path/to/your/scripts/folder/userScripts/python-scripts/<script_name>.py
```

To deactivate the virtual enviroment
```bash
deactivate
```

## Updating
To update the scripts to the latest version run the following command in your terminal:
```bash
cd /path/to/your/scripts/folder/userScripts
git pull
```