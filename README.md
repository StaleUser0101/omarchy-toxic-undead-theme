# Toxic Undead

[![A skeletal hand gripping the cracked Omarchy wordmark](backgrounds/6-omarchy-undead.jpg)](backgrounds/6-omarchy-undead.jpg)

A dark, zombie-inspired Omarchy theme featuring gritty horror-comic artwork, toxic green accents, aged bone typography, and six original undead wallpapers.

[Desktop](#desktop-preview) · [Wallpapers](#wallpaper-collection) · [Install](#installation) · [Palette](#color-palette) · [Changelog](CHANGELOG.md)

## Features

- Six horror-comic scenes, from the flooded streets of Toxic Ruin to the custom undead Omarchy wordmark.
- Muted greens on charcoal, acid green for focus and aged bone for text.
- A complete 16-color ANSI palette and coordinated Arcade application icons.
- Native Omarchy integration with no extra theme packages on the tested build.

## Desktop preview

**Foot and Folio** · The bright green border marks the focused terminal. The bar shows the current workspace above the wallpaper collection.

![Folio and Foot on the live Toxic Undead desktop](docs/desktop.png)

**Application launcher** · Arcade icons over Omarchy Undead.

![Omarchy launcher with Arcade icons](preview.png)

## Wallpaper collection

Open any image for its full 1920 × 1200 edition.

| Undead Host | Rotline Gang |
| :---: | :---: |
| [![Undead Host](backgrounds/1-undead-host.jpg)](backgrounds/1-undead-host.jpg) | [![Rotline Gang](backgrounds/2-rotline-gang.jpg)](backgrounds/2-rotline-gang.jpg) |

| Toxic Ruin | Necro Signal |
| :---: | :---: |
| [![Toxic Ruin](backgrounds/3-toxic-ruin.jpg)](backgrounds/3-toxic-ruin.jpg) | [![Necro Signal](backgrounds/4-necro-signal.jpg)](backgrounds/4-necro-signal.jpg) |

| Graveyard Mutants | Omarchy Undead |
| :---: | :---: |
| [![Graveyard Mutants](backgrounds/5-graveyard-mutants.jpg)](backgrounds/5-graveyard-mutants.jpg) | [![Omarchy Undead](backgrounds/6-omarchy-undead.jpg)](backgrounds/6-omarchy-undead.jpg) |

The optional `toxic-undead-wallpapers-4k-v1.0.0.zip` release asset contains six 3840 × 2160 JPEGs. These 16:9 editions are upscaled from smaller generated originals. The 16:10 desktop editions include extra space above each scene.

## Installation

The intended v1.0.0 destination is `StaleUser0101/omarchy-toxic-undead-theme` on GitHub. Once published, install and activate it with Git through Omarchy.

```bash
omarchy theme install https://github.com/StaleUser0101/omarchy-toxic-undead-theme
```

Alternatively, open the Omarchy menu, choose **Install → Style → Theme**, paste the same URL and press Enter. Back up any local edits first. This installer replaces an existing theme of the same name.

## Theme activation

To return to Toxic Undead, run `omarchy theme set "Toxic Undead"`. Cycle the six scenes with `omarchy theme bg next`.

Choose the bundled pixel icons separately with `omarchy icons set Arcade`. The choice persists across themes. Check your previous set with `omarchy icons current` before switching.

## Color palette

![Desktop swatches and the 16 ANSI colors](docs/palette.png)

Acid green marks focus and active windows. Aged bone carries the text,
with dusty purple, ochre and rust orange for smaller accents. The shell
uses charcoal panels. Terminal selections use a deep olive background.

| Desktop role | Hex | Desktop role | Hex |
| --- | --- | --- | --- |
| Acid green | #A4C639 | Aged bone | #D8D3B5 |
| Bright lime | #C1D94B | Secondary text | #A39F88 |
| Decay green | #748C36 | Dusty purple | #A0749A |
| Selection | #414D27 | Rust orange | #CF793D |
| Charcoal | #080A08 | Ochre | #D1BA64 |
| Panel | #141713 | Error red | #C85F5F |
| Elevated | #22271E | Cyan | #6EA69A |
| Inactive border | #59634C | Blue | #7895B2 |

### Terminal colors


| ANSI | Normal | Bright |
| --- | --- | --- |
| Black | #080A08 | #7B886A |
| Red | #C85F5F | #E07878 |
| Green | #A4C639 | #C1D94B |
| Yellow | #D1BA64 | #E8D58A |
| Blue | #7895B2 | #A0B9D1 |
| Magenta | #A0749A | #BD8BB6 |
| Cyan | #6EA69A | #91C9BC |
| White | #D8D3B5 | #F0ECD8 |

Additional [palette](colors.toml) values include dark background `#060806`, darker background `#040504`, light foreground `#E5E0C6` and brown `#AC794E`. Bright black doubles as muted text.

Foot text on charcoal measures 13.15:1, selected text on olive 7.64:1 and selected launcher text on the elevated surface 7.78:1. ANSI black matches the background.

## Compatibility

Tested on **Omarchy 4.6.0.r9178.g7c74bf7-1** with Hyprland and Quickshell. Other builds are untested. Git is required for URL installation. Arcade is optional and applies to supported apps. Folder icons can differ. Keyboard lighting requires compatible hardware.

On this build the Git installer retains [shell.toml](shell.toml) and [keyboard.rgb](keyboard.rgb). Omarchy generates terminal settings and Hyprland borders from the palette. No executable overrides are required. The [registry](https://github.com/omacom/omarchy-theme-registry) describes a narrower marketplace installation that omits these two files. Shell details may differ there. Use the URL method above for the tested behavior.

## License and credits

Created and maintained by **StaleUser0101**. The six wallpaper illustrations were made with OpenAI image generation. No exclusive copyright is claimed over purely AI-generated material.

- **Configuration, supporting code and documentation text** by the project are licensed under [MIT](LICENSE).
- **Desktop and UHD wallpapers** are licensed under [CC BY 4.0](docs/ARTWORK.md) only for rights StaleUser0101 holds and can license. Third-party trademarks, branding and other third-party intellectual property are excluded, as are screenshots and palette graphics.

**Distribution of the complete collection remains on hold.** Omarchy Undead adapts the Omarchy Plymouth wordmark. The maintainer reports requesting permission by email. Authorization to distribute the modified wordmark is pending.

Thanks to [Omarchy](https://omarchy.org/manual/making-your-own-theme/) for the desktop, theme system and Arcade icons.

Toxic Undead is an unofficial community theme for Omarchy. It is not affiliated with, sponsored by, or endorsed by the Omarchy Foundation. Omarchy branding and trademarks remain the property of their respective rights holders.
