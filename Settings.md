# Settings reference

Monitask settings are stored in `.INI` plain text files.

Each config file consists of global settings and sections with local settings. Each setting is of form `name = value`, where `name` may contain `[]` notation to indicate arrays and `value` may contain references to environment variables and a special `DIR` constant, containing the program folder. `value` may be split on multiple lines if it is wrapped with double quote (`"`) characters.

Sections are started with `[section name]` line. Settings on lines following `[section name]` line only apply to `section name` section.

Global settings precede the first section of each config file. After the first section declaration there is no way to declare any global setting.

There is a possibility to include other config files from another config file. There are two types of config files:

- one main configuration file and
- zero to many block configuration files.

Config file, specified on command line call to `run-monitask.php` command (or default config if not specified) is considered a main configuration file. It provides overall information on what periods are defined and what type of support is used for storing and exporting data.

Files included from other config files are considered block configuration files. They provide information about a particular block of metrics (one block per file).

Main settings `period`, `datastore` and `export` may only appear in Main configuration file, not block files.

By contrast, block settings may appear in main config file, but will only describe one block.

See also:
- [http://wikipedia.org/wiki/INI_file](http://wikipedia.org/wiki/INI_file)
- [http://php.net/function.parse-ini-file.php](http://php.net/function.parse-ini-file.php)

## Main configuration file

May be provided as a second argument to `run-monitask.php` script. Otherwise the default value is `ini/monitask.ini`.

### `period` global directive

### `datastore` section

#### `type` directive

#### `filename` directive

#### `start_time` directive

#### `bins` directive

#### `ajax_method` directive

### `export` section

#### `type` directive

#### `export_dir` directive

## Block configuration files

### `block` global directive

### `include` global directive

### `commands` section

### graph items sections