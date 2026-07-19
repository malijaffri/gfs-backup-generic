# gfs-backup-generic

A small, generic POSIX shell script implementing Grandfather-Father-Son (GFS) backup rotation.

The script is intentionally simple. It creates a daily backup by executing a user-supplied command, optionally promotes
that backup to weekly and monthly snapshots, and prunes old backups according to a configurable retention policy.

It is designed to be easy to audit, modify, and integrate into existing automation.

## Features

* POSIX `sh` compatible.
* Generic: works with any backup command.
* Daily, weekly, and monthly backup rotation.
* Configurable retention policy.
* Small and easy to customize.

## Requirements

The script targets typical GNU/Linux systems and relies on common Unix utilities such as:

* `sh`
* `find`
* `cp`
* `sort`
* `head`

The pruning logic uses GNU `head`'s negative-count syntax (`head -n -N`), so GNU coreutils are required.

## Usage

```sh
gfs-backup-generic BACKUP_DIR PROJECT EXTENSION BACKUP_COMMAND [CONFIG_FILE]
```

Example:

```sh
gfs-backup-generic \
    ~/backups \
    proj \
    sql.gz \
    'mysqldump my_database | gzip > "$BACKUP_FILE"'
```

This creates a file similar to:

```text
~/backups/proj-daily-2026-07-19.sql.gz
```

If the current day matches the configured weekly or monthly schedule, corresponding weekly and/or monthly copies are
also created.

With a per-project configuration:

```sh
gfs-backup-generic \
    ~/backups \
    proj \
    sql.gz \
    'mysqldump my_database | gzip > "$BACKUP_FILE"' \
    /path/to/proj.conf
```

If the configuration file lives alongside the script invoking `gfs-backup-generic`, you can instead pass:

```sh
"$(dirname "$0")"/proj.conf
```

## How it works

The script sets the environment variable `BACKUP_FILE` and executes your backup command using `sh -c`:

```sh
BACKUP_FILE="..." sh -c "$BACKUP_COMMAND"
```

Your command should write its output to `"$BACKUP_FILE"`.

Examples:

```sh
'mysqldump mydb | gzip > "$BACKUP_FILE"'
```

```sh
'pg_dump mydb | gzip > "$BACKUP_FILE"'
```

```sh
'tar czf "$BACKUP_FILE" /srv/www'
```

Any command that writes to the supplied path can be used.

When invoking `gfs-backup-generic` from another script, export any values `BACKUP_COMMAND` needs via the environment:

```sh
SOURCE_DIR="$(dirname "$0")" \
gfs-backup-generic \
    ~/backups \
    app \
    tar.gz \
    'tar czf "$BACKUP_FILE" -C "$SOURCE_DIR" .env storage/media storage/documents'
```

`BACKUP_COMMAND` is executed in a fresh `sh` process. Environment variables from the calling process
(including `BACKUP_FILE`) are available, but shell variables and positional parameters from the calling shell are not
unless exported.

## Configuration

By default, retention is configured directly in the script:

```sh
WEEKLY_BACKUP_DAY=7    # Sunday. Hint: 1 (Mon) to 7 (Sun)
MONTHLY_BACKUP_DAY=1   # 1st of every month. Hint: 1 to 31

KEEP_DAILY_BACKUPS=7   # A full week of daily backups
KEEP_WEEKLY_BACKUPS=4  # A full month of weekly backups
KEEP_MONTHLY_BACKUPS=2 # 2 monthly backups
```

The default policy keeps:

* 7 daily backups (a full week)
* 4 weekly backups (a full month)
* 2 monthly backups

Optionally, a fifth argument may specify a configuration file. The file is executed as a shell script immediately after
the default configuration is defined, allowing any subset of the configuration variables to be overridden on a
per-project basis.

Example:

```sh
KEEP_DAILY_BACKUPS=30
KEEP_WEEKLY_BACKUPS=8
KEEP_MONTHLY_BACKUPS=12
```

Any variables omitted from the configuration file retain their default values.

The promotion logic currently uses `cp`, but it can easily be replaced with hard links, symbolic links, reflinks,
snapshots, or any other mechanism appropriate for your storage.

## File naming

Backups are named using the following format:

```text
<project>-daily-YYYY-MM-DD.<extension>
<project>-weekly-YYYY-MM-DD.<extension>
<project>-monthly-YYYY-MM-DD.<extension>
```

Since the date is ISO 8601 (`YYYY-MM-DD`), simple alphabetical sorting is sufficient to determine chronological order.

## License

Copyright (c) 2026 malijaffri

BSD 3-Clause License. See the `LICENSE` file for details.
