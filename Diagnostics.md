# Diagnostics

The app keeps a log of speed limit lookups. Each row has the time, position, your speed, the limit found, the road name, the status and the provider.

## What it is for

When a limit looks wrong or missing, the log shows which provider answered and what it returned. It is the first place to look before you open an issue.

## Export

**Export CSV** writes the whole log to a file you can share. The file has one header row and one row per lookup.

## Clear

**Clear log** deletes the log in memory and in the database. The app reports an error if the database wipe fails, so it never claims the log is gone when it is not.

## Limits

- The log is stored in a local database, so it survives an app restart.
- It keeps the newest rows only. Older rows are trimmed when the table passes its cap.
- Nothing is uploaded. The log stays on the phone until you export or clear it.
