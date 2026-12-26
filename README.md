# health-connect-cli

Query your Android Health Connect data from the Linux command line.
`bin/sync-health-connect` downloads a scheduled export from Google Drive
and extracts its SQLite database.

## Getting started

1. In Health Connect, go to **Manage data → Backup and restore → Scheduled export**.
   Choose Google Drive and wait for the first backup.
2. Install Bash, [rclone](https://rclone.org/drive/), `unzip` and `sqlite3`.
   Run `rclone config` to set up a Google Drive remote.
3. Edit `bin/sync-health-connect` to match your remote and backup path.
   The script assumes `gdrive:Health Connect (2).zip`.

From the repository root, run the sync and list the available tables:

```sh
bash bin/sync-health-connect
sqlite3 -readonly "$HOME/.local/share/health-connect/health.db" '.tables'
```

Run the script again whenever you want to refresh the database, or schedule
it with cron. It skips extraction if the database is already up to date.

Both `health.zip` and `health.db` contain personal health data. Keep them private.
