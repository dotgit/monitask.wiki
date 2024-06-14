# Monitask installation

## Shortcut version

Install from GitHub, create datastore file and put an HTML template into the web folder:

```shell
git clone https://github.com/dotgit/monitask.git
chmod +x monitask/configure-linux.sh
```

> An experimental install script is provided under `monitask/configure-linux.sh`, which will try it's best in pre-configuring your installation and running the following instructions automatically.
> You will still have to add the crontab job and configure web access on your server.
```shell
monitask/configure-linux.sh
```
> If it fails, you can review the process manually starting at this point:

```shell
chmod +x monitask/run-monitask.php
sudo mkdir /var/lib/monitask
sudo mkdir /var/www/monitask
sudo monitask/run-monitask.php --datastore
sudo sh -c 'monitask/run-monitask.php --template > /var/www/monitask/index.html'
```
## Requirements

Monitask is written in PHP and may be run on any *NIX - like OS. The code below is provided for Linux.

If you do not have PHP with `json` and `mbstring` extensions installed, run the following code:

```shell
sudo apt install php-cli php-json php-mbstring
```

If PHP is already installed, check for the `json` and `mbstring` modules:

```shell
php -m
```

If the modules do not appear as installed extensions, install them:

```shell
sudo apt install php-json php-mbstring
```

## Installation

To install Monitask you need to select a program folder, a datafile location and a folder for exporting metrics.

### Program folder

We'll create program folder in our home directory by cloning the `monitask` repository from GitHub:

```shell
git clone https://github.com/dotgit/monitask.git
```

This command creates `monitask` directory, where the program and default config files are stored. When Monitask is called without specifying the location of its config file, it starts with the `ini/monitask-linux.ini` file inside the program folder.

### Datafile location

Monitask has a flexible plugin-based architecture. Default datastore is of type CSV and stores data in a single `.csv` file. Check the `ini/monitask-linux.ini` file section `[datastore]` and `filename` directive to find out the location of datastore file. See [Config files][] for detailed discussion about config files parsing rules.

Default datastore file location is `/var/lib/monitask/monitask.csv`.

```shell
sudo mkdir /var/lib/monitask
```

To create the file run the following command:

```shell
sudo monitask/run-monitask.php --datastore
```

This command creates a new datastore file (or exits with an error if the file already exists).

### Export folder

Check the `[export]` section of config file and `export_dir` directive. It contains the folder where the exported JSON files will be generated when Monitask is invoked with `--export` argument.

Default export folder is `/home/www/monitask`. You may change the directive to point to existing folder or create a new export folder:

```shell
sudo mkdir /var/www/monitask
```

If creating a new folder, be sure to modify your web server configuration accordingly.

The template HTML file will contain the list and placeholders for all graphs. This file will be served from your web folder. To generate it, run the following command:

```shell
monitask/run-monitask.php --template > /var/www/monitask/index.html
```

or, if the web folder is configured with specific permissions:

```shell
sudo sh -c 'monitask/run-monitask.php --template > /var/www/monitask/index.html'
```

That's it, Monitask is installed, now to finish up you'll need to update some default presets in its `ini/monitask-linux.ini` file and add it to your crontab file. Proceed to [Configuration](Configuration) section.

[config files]: Configuration#configuring-with-ini-files
