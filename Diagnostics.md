# Diagnostics

The app keeps a log of speed limit lookups. Each row has the time, position, your speed, the limit found, the road name, the status and the provider.

## What it is for

When a limit looks wrong or missing, the log shows which provider answered and what it returned. It is the first place to look before you open an issue.

## Where the buttons are

- **Trip History screen:** the bug icon exports the log, the sweep icon clears it.
- **Trip detail screen:** the buttons **Export Speed Diagnostic Log (.csv)** and **Clear Speed Diagnostic Log**.

## Export

The export writes a CSV file. The suggested name is `speed_diagnostics.csv`. The file has one header row and one row per lookup.

## Clear

**Clear** asks for confirmation, then deletes the log in memory and in the database. The app reports an error if the database wipe fails, so it never claims the log is gone when it is not.

## Limits

- The log is stored in a local database, so it survives an app restart.
- The app keeps the newest 500 rows in memory and the newest 20,000 rows in the database. Older rows are trimmed.
- Nothing is uploaded. The log stays on the phone until you export or clear it.
