# Local Installation

## Clone Repository

If you've already clone the repo to your local system you can skip this step. If not, you can clone the repo by running the following command in your terminal:

```bash
cd /path/to/your/scripts/folder
git clone https://github.com/Drazzilb08/userScripts.git
```

For optimal setup it would be best to create a virtual environment for the scripts to run in. This will help to keep the dependencies for the scripts separate from the rest of your system. To create a virtual environment run the following command in your terminal:

```bash
cd /path/to/your/scripts/folder/userScripts
python3 -m venv .venv
```

Next you'll need to install the requirements

```bash
cd /path/to/your/scripts/folder/userScripts/
source .venv/bin/activate
cd /path/to/your/scripts/folder/userScripts/
pip install -r requirements.txt
```

## Usage

To run any of the scripts you'll need to activate the virtual environment you created earlier. To do this run the following command in your terminal:

Note: Scripts can be ran individually using main.py <script_name> if ran just as main.py the internal scheduler will take effect. This is recommended if the script will be ran in the background.

```bash
cd /path/to/your/scripts/folder/userScripts
source .venv/bin/activate
python3 /path/to/your/scripts/folder/userScripts/main.py <optional_script_name>
```

Example:

```bash
cd /path/to/your/scripts/folder/userScripts
source .venv/bin/activate
python3 /path/to/your/scripts/folder/userScripts/main.py poster_renamerr
```

To deactivate the virtual environment

```bash
deactivate
```

## Updating

To update the scripts to the latest version run the following command in your terminal:

```bash
cd /path/to/your/scripts/folder/userScripts
git pull
```
