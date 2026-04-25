# Building from Source

## Build Commands

Run a debug build:

```bash
cargo build
```

Run a release build:

```bash
cargo build --release
```

The release binary is produced in `target/release`.

## Packaging Scripts

RepoRocket includes helper scripts that package the release binary and image assets into `dist/`:

```bash
scripts/compile_linux.sh
scripts\compile_windows.bat
```

## Notes

- Build metadata is managed by `build.rs`.
- UI is defined in Slint and compiled as part of the Rust build.

## Next pages

- [Installation](Installation.md)
- [Usage](Usage.md)
- [Themes and Customization](Themes-and-Customization.md)
- [Troubleshooting](Troubleshooting.md)
