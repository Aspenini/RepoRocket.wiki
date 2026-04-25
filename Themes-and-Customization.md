# Themes and Customization

RepoRocket includes built-in themes and supports custom theme folders.

## Built-in Themes

- Default Dark
- Default Light

## Custom Themes

Create a folder at:

`themes/<theme-name>/theme.yaml`

Example:

```yaml
main-background: "#101419"
panel-background: "#0b0f14"
button-color: "#17202b"
button-hover-color: "#202a37"
text-color: "#f6f8fb"
muted-text-color: "#aeb8c5"
accent-color: "#2f5f8f"
border-color: "#283241"
selected-surface-color: "#284b72"
placeholder-color: "#222b36"
progress-track-color: "#202832"
overlay-color: "#050607"
modal-color: "#1b222c"
danger-color: "#d64040"
danger-text-color: "#ff5a5a"
```

## Notes

- Only recognized color keys are applied.
- Invalid values are ignored and defaults remain in place.

## Next pages

- [Usage](Usage.md)
- [Building from Source](Building-from-Source.md)
- [Troubleshooting](Troubleshooting.md)
- [FAQ](FAQ.md)
