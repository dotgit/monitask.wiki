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

Main settings `datastore` and `export` may only appear in Main configuration file, not block files.

By contrast, block settings may appear in main config file, but will only describe one block.

See also:
- [http://wikipedia.org/wiki/INI_file](http://wikipedia.org/wiki/INI_file)
- [http://php.net/function.parse-ini-file.php](http://php.net/function.parse-ini-file.php)

## Main configuration file

May be provided as a second argument to `run-monitask.php` script. Otherwise the default value is `ini/monitask.ini`.

### `datastore` section

#### `period` directive

Describes number of periods, their labels and lengths. 

Example:
```
period['by day'] = "-2 days"
period['by week'] = "-9 days"
period['by month'] = "-45 days"
period['by year'] = "-450 days"
```

This structure describes 4 periods, each represented by its name and a [`strtotime()` pattern](http://php.net/datetime.formats.relative.php) that indicates a point in time relative to current time. The first period is named `by day` and will hold information about 2 days of metrics. Which in turn represents 172800 seconds.

Each metric will be registered in every period. Each period will be devised on a number of bins. A bin represents a point on horizontal (time) axis.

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