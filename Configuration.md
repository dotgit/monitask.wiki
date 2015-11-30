# Monitask configuration

All the configuration is done with two mechanisms:
- describing how to obtain, store and export system metrics via configuration files and
- programming the collection and export tasks via corresponding system tools (`/etc/crontab` file).

## Configuring with INI files

To configure 

## Programming tasks

For the collection process to start every 5 minutes, add the following line to your `/etc/crontab` file:

```
*/5 * * * * root /DIR/run-monitask.php --collect && /DIR/run-monitask.php --export
```

Change the `DIR` to the program folder. This way the collection process will be launched on 0, 5, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55 minute of each hour.

The export process will regenerate the JSON files with new data. It must be run after the metrics are collected with the following line in `/etc/crontab`:

```
1,5,11,16,21,26,31,36,41,46,51,56 * * * * root /DIR/run-monitask.php --export
```

Another way to launch 