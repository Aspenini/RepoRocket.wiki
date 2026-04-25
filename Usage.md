# Usage

How to search, download, manage your library, sync saves, and set artwork.

## Search and providers

RepoRocket can search **GitHub**, **GitLab**, and **Internet Archive**.

1. Enter a query.
2. Choose a provider (in Settings or the search UI, depending on version).
3. Open a result to load releases or downloadable files.

**GitHub** uses repository search and release assets. **GitLab** searches projects and reads release sources and links. **Internet Archive** uses search metadata, then lists files for the chosen item.

## Downloads

After you pick a file:

- Downloads go to `applications/<app>/<app>`.
- If that folder already exists, you are prompted for a new app folder name.
- `.zip` archives are extracted and the usual single nested folder layout is flattened.

## Library and executables

Apps in the library come from folders under `applications/`. Each entry can show a name, selected executable, and optional artwork.

When a download finishes, RepoRocket scans for launchable files and asks you to pick one. Common types:

- Windows: `.exe`, `.bat`, `.cmd`
- Linux: `.sh`, `.appimage`
- macOS: `.app`

The chosen path is stored in `saves/reporocket/config.json`. **Launch** runs that executable from its app directory. **Delete** removes the app folder under `applications/` after you confirm.

## Cloud saves

You can point each app at a folder whose contents should be copied into RepoRocket’s save area.

1. In the library, pick an app and set its cloud save source folder.
2. RepoRocket records the path in `saves/reporocket/config.json`.
3. **Sync** copies everything under that source into `saves/<app>` (recursive). If the source path is missing, sync fails and the status line should explain.

Use a dedicated save folder per app when you can, and re-sync before backups or moving machines.

## Library artwork (SteamGridDB)

Optional: set a **SteamGridDB** API key in Settings or via the `STEAMGRIDDB_API_KEY` environment variable.

1. From the library, open artwork for an app.
2. Search for a game name, pick a result, browse landscape grid images, then apply one.

Applied images live under `saves/reporocket/artwork/`. Previews are cached under `saves/reporocket/cache/`.

---

- [Home](Home.md)
- [Themes and Customization](Themes-and-Customization.md)
- [Troubleshooting](Troubleshooting.md)
