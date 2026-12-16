# Disco Elysium Omarchy Theme

A dark, warm, muted Omarchy theme inspired by *Disco Elysium*.

## Install

```bash
omarchy theme install https://github.com/wyhuang/omarchy-disco-elysium-theme.git
```

The repo name installs the theme as `disco-elysium`.

## What is included

- `colors.toml` — the palette
- `backgrounds/1-disco-elysium.jpg`
- `backgrounds/2-disco-elysium.jpg`
- `backgrounds/3-disco-elysium.jpg`

Wallpapers are from Disco Elysium promotional/community artwork sources. Please respect the original artists’ rights.

## Palette

Disco Elysium - melancholic noir (desaturated watercolor washes, high-contrast shadows):

- Backgrounds: deep charcoal-brown / near-black shadows (`#191716`, `#141211`, `#0f0e0d`)
- Text: desaturated parchment (`#d2cbc0`) with warm gray-muted tones
- Accent: muted red burst (`#c47a63`)
- Selection: dark warm brown (`#3a3231`)
- Core colors: muted red, burnt sienna, desaturated ochre, muted olive, watercolor blue-green, muted blue, dusty mauve, warm brown
- Brights: softened/lifted versions of the same hues for contrast

## Startup wallpaper intro

Omarchy themes ship static wallpapers only. A startup intro is a local video placed next to a wallpaper with the **same filename stem**, for example:

```text
backgrounds/1-disco-elysium.jpg
backgrounds/intros/1-disco-elysium.mp4
```

This repo does **not** include the intro video (large and copyrighted). To recreate the 20-second 4K intro from a local Disco Elysium game asset (`~/Videos/standard.movie`, 0:40–1:00):

```bash
mkdir -p ~/.config/omarchy/themes/disco-elysium/backgrounds/intros

ffmpeg -ss 40 -t 20 -i "$HOME/Videos/standard.movie" \
  -vf "scale=3840:2160:flags=lanczos,fps=30,fade=t=in:st=0:d=0.8,format=yuv420p" \
  -an -c:v libx264 -preset slow -crf 18 -movflags +faststart \
  "$HOME/.config/omarchy/themes/disco-elysium/backgrounds/intros/1-disco-elysium.mp4"

cp "$HOME/.config/omarchy/themes/disco-elysium/backgrounds/intros/1-disco-elysium.mp4" \
   "$HOME/.config/omarchy/themes/disco-elysium/backgrounds/intros/2-disco-elysium.mp4"

omarchy theme bg intro enable
```

If you do not have that asset, any local 20-second video can be used; just save it with the matching wallpaper stem.
