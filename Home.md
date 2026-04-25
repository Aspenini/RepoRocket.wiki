# RepoRocket Wiki

Welcome to the RepoRocket wiki.

RepoRocket is a native Rust + Slint desktop launcher for finding, downloading, organizing, and launching apps from GitHub, GitLab, and Internet Archive.

## Start here

- [Installation](Installation.md)
- [Building from Source](Building-from-Source.md)
- [Usage](Usage.md) — search, downloads, library, cloud saves, artwork
- [Themes and Customization](Themes-and-Customization.md)
- [Troubleshooting](Troubleshooting.md)
- [FAQ](FAQ.md)

## Core features

- Search GitHub, GitLab, and Internet Archive.
- Browse releases and downloadable files.
- Download into isolated `applications/<app>/<app>` folders.
- Extract `.zip` downloads and flatten single nested archive folders.
- Pick app executables and launch from a local library.
- Add and sync per-app cloud save folders.
- Search and apply artwork from SteamGridDB.
- Use built-in themes and optional custom themes.

## Runtime paths

- `applications/`: downloaded applications.
- `saves/reporocket/config.json`: executable paths and cloud save folders.
- `saves/reporocket/settings.json`: UI settings and SteamGridDB key.
- `saves/reporocket/artwork/`: selected library artwork.
- `saves/reporocket/errorlogs.json`: recoverable runtime errors.
- `themes/`: optional custom `theme.yaml` folders.
