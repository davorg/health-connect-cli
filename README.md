# health-connect-cli

Query your Android Health Connect data from the Linux command line.
`bin/sync-health-connect` downloads a scheduled export from Google Drive
and extracts its SQLite database.

## Getting started

1. In Health Connect, go to **Manage data → Backup and restore → Scheduled export**.
   Choose Google Drive and wait for the first backup.
2. Install Bash, [rclone](https://rclone.org/drive/), `unzip` and `sqlite3`.
   Run `rclone config` to set up a Google Drive remote.
3. The default backup is `gdrive:Health Connect.zip` in the root of Google Drive.
   For a different remote, folder or filename, set `HEALTH_CONNECT_SOURCE`
   in your shell or crontab. For example, if the backup is in a folder:

   ```sh
   export HEALTH_CONNECT_SOURCE="gdrive:Health Connect/Health Connect.zip"
   ```

From the repository root, run the sync and list the available tables:

```sh
bash bin/sync-health-connect
sqlite3 -readonly "$HOME/.local/share/health-connect/health.db" '.tables'
```

Run the script again whenever you want to refresh the database, or schedule
it with cron. It skips extraction if the database is already up to date.

Both `health.zip` and `health.db` contain personal health data. Keep them private.
