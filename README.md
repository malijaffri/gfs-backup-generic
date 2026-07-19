# gfs-backup-generic

A small, generic POSIX shell script implementing Grandfather-Father-Son (GFS) backup rotation.

The script is intentionally simple. It creates a daily backup by executing a user-supplied command, optionally promotes that backup to weekly and monthly snapshots, and prunes old backups according to a configurable retention policy.

It is designed to be easy to audit, modify, and integrate into existing automation.

## Features

* POSIX `sh` compatible.
* Generic: works with any backup command.
* Daily, weekly, and monthly backup rotation.
* Configurable retention policy.
* No external configuration files.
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
gfs-backup-generic BACKUP_DIR PROJECT EXTENSION BACKUP_COMMAND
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

If the current day matches the configured weekly or monthly schedule, corresponding weekly and/or monthly copies are also created.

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

## Configuration

Retention is configured directly in the script:

```sh
WEEKLY_BACKUP_DAY=7
MONTHLY_BACKUP_DAY=1

KEEP_DAILY_BACKUPS=7
KEEP_WEEKLY_BACKUPS=4
KEEP_MONTHLY_BACKUPS=2
```

The default policy keeps:

* 7 daily backups
* 4 weekly backups
* 2 monthly backups

The promotion logic currently uses `cp`, but it can easily be replaced with hard links, symbolic links, reflinks, snapshots, or any other mechanism appropriate for your storage.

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
