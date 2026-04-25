# RepoRocket Wiki

Welcome to the RepoRocket wiki.

RepoRocket is a native Rust + Slint desktop launcher for finding, downloading, organizing, and launching apps from GitHub, GitLab, and Internet Archive.

## Start Here

- [Installation](Installation.md)
- [Building from Source](Building-from-Source.md)
- [Using Search Providers](Using-Search-Providers.md)
- [Library and Executable Selection](Library-and-Executable-Selection.md)
- [Cloud Save Setup](Cloud-Save-Setup.md)
- [Artwork (SteamGridDB)](Artwork-SteamGridDB.md)
- [Themes and Customization](Themes-and-Customization.md)
- [Troubleshooting](Troubleshooting.md)
- [FAQ](FAQ.md)

## Wiki Plan

This wiki is split into focused pages so users can quickly find what they need:

- Setup and build pages for contributors and local users.
- Feature guides for search, downloads, launch configuration, cloud saves, artwork, and themes.
- Support pages for common problems and repeat questions.

## Core Features

- Search GitHub, GitLab, and Internet Archive.
- Browse releases and downloadable files.
- Download into isolated `applications/<app>/<app>` folders.
- Extract `.zip` downloads and flatten single nested archive folders.
- Pick app executables and launch from a local library.
- Add and sync per-app cloud save folders.
- Search and apply artwork from SteamGridDB.
- Use built-in themes and optional custom themes.

## Runtime Paths

- `applications/`: downloaded applications.
- `saves/reporocket/config.json`: executable paths and cloud save folders.
- `saves/reporocket/settings.json`: UI settings and SteamGridDB key.
- `saves/reporocket/artwork/`: selected library artwork.
- `saves/reporocket/errorlogs.json`: recoverable runtime errors.
- `themes/`: optional custom `theme.yaml` folders.
