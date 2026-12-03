# prax81-WIP

Work-in-progress Omarchy theme, started as a clone of Last Horizon.

## Font

Designed for JetBrainsMono Nerd Font, Omarchy's default monospace font
(SIL Open Font License 1.1). An Omarchy theme cannot set the font itself;
the font is a system setting. To match:

```bash
omarchy font set "JetBrainsMono Nerd Font"
```

## Folder icons

`icons/Yaru-prax81/` is the Yaru-purple icon set with its colour reduced to
the grey-lavender of this theme. `icons.theme` names it. An Omarchy theme
cannot install an icon set, so link it once:

```bash
ln -sfn "$PWD/icons/Yaru-prax81" ~/.local/share/icons/Yaru-prax81
```

The icons are derived from [Yaru](https://github.com/ubuntu/yaru) and stay
under its licence, CC BY-SA 4.0.
