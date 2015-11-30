# Monitask configuration

All the configuration is done with two mechanisms:
- describing how to obtain, store and export system metrics via configuration files and
- programming the collection and export tasks via corresponding system tools (`/etc/crontab` file).

## Configuring with INI files

Config files are used for the following purposes:

- define which plugin to use for datastore (default is `csv`),
- define which plugin to use for data export (default is `gcharts`),
- define periods for data collection (default is 4 periods)
- include other config files,
- define commands that will return system metrics,
- define blocks of graphs and
- describe characteristics of each graph, including displayed metrics.

Each config file consists of global settings and sections with local settings. Each setting is of form `name = value`, where `name` may contain `[]` notation to indicate arrays and `value` may contain references to environment variables and a special `DIR` constant, containing the program folder.

Sections are started with `[section name]` line. Settings on lines following `[section name]` line only apply to `section name` section.

Global settings precede the first section of each config file. After the first section declaration there is no way to declare any global setting.

For example, consider the following .INI file:

```
period['by day'] = "-2 days"
period['by week'] = "-9 days"
period['by month'] = "-45 days"
period['by year'] = "-450 days"

include[] = DIR"/ini/system.ini"
include[] = DIR"/ini/network.ini"
include[] = DIR"/ini/disk.ini"
include[] = DIR"/ini/mail.ini"
include[] = DIR"/ini/mysql.ini"

[datastore]
type = csv
filename = "/var/db/monitask.csv"
ajax_method = "POST"
start_time = "2015-11-18"
bins = 100

[export]
type = gcharts
export_dir = /home/www/monitask
```

This config file declares 2 global settings, `period` and `include` arrays, a `datastore` section with `type`, `filename`, `ajax_method`, `start_time` and `bins` settings and an `export` section with `type` and `export_dir` settings.

JSON representation of `period` section:
```
{
  "by day":"-2 days",
  "by week":"-9 days",
  "by month":"-45 days",
  "by year":"-450 days"
}
```

JSON representation of `include` section:
```
[
  "/home/username/monitask/system.ini",
  "/home/username/monitask/network.ini",
  "/home/username/monitask/disk.ini",
  "/home/username/monitask/mail.ini",
  "/home/username/monitask/mysql.ini"
]
```

As you may see, `DIR` const was replaced automatically by Monitask program folder, which in this example was `/home/username/monitask`.

See also:
- [http://wikipedia.org/wiki/INI_file](http://wikipedia.org/wiki/INI_file)
- [http://php.net/function.parse-ini-file.php](http://php.net/function.parse-ini-file.php)

## Programming crontab tasks

Before configuring the `/etc/crontab` file you must assure that the commands run smoothly without errors. Please run the following from your shell:

```
$ sudo /PF/run-monitask.php --collect
$ sudo /PF/run-monitask.php --export
```

Replace the two appearances of `/PF/` by Monitask program folder.

For the collection process to start every 5 minutes and be followed by metrics export, add the following line to your `/etc/crontab` file:

```
*/5 * * * * root /PF/run-monitask.php --collect && /PF/run-monitask.php --export
```

Replace the two appearances of `/PF/` by Monitask program folder. This way the collection and export processes will be launched on 5-minute interval under root user account. All errors during execution of cron scripts are sent to the corresponding mail account.

The export process will regenerate all the JSON files requested by template file with the new data.
