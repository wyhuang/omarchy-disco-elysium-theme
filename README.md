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

English names for the hex values in `colors.toml`:

- Backgrounds: near-black warm brown, dark brown-black, almost black, dark charcoal brown
- Text: warm light beige, pale beige, warm greige, warm gray
- Accent: muted gold
- Selection: dark brown
- Muted: muted warm gray
- Core colors: brick red, gold, burnt orange, olive green, muted sea green, steel blue, dusty mauve, tan brown
- Bright colors: soft red, light gold, sage green, soft seafoam, light steel blue, dusty pink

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
