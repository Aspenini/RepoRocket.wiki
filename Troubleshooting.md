# Troubleshooting

## App Does Not Launch

- Verify an executable has been selected for the app.
- Confirm the executable path still exists on disk.
- Re-select the executable if files were moved.

## Download Fails

- Check your internet connection.
- Verify the selected source still hosts the release file.
- Try a different release asset for the same app.

## No Artwork Results

- Confirm the SteamGridDB API key is set and valid.
- Try broader search terms (for example, base game name only).

## Theme Does Not Apply

- Ensure `theme.yaml` is in `themes/<name>/theme.yaml`.
- Check that color values are valid hex strings.

## Cloud Save Sync Fails

- Verify source folder exists and is readable.
- Ensure you have write permissions in the RepoRocket folder.

## Logs

Recoverable runtime errors are stored in:

`saves/reporocket/errorlogs.json`

## Next pages

- [Usage](Usage)
- [FAQ](FAQ)
- [Home](Home)