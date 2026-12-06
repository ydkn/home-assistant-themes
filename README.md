# ydkn theme

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/docs/faq/custom_repositories)
[![Validate](https://github.com/ydkn/home-assistant-themes/actions/workflows/validate.yaml/badge.svg)](https://github.com/ydkn/home-assistant-themes/actions/workflows/validate.yaml)

A frosted-glass Home Assistant theme that puts one continuous photo behind the sidebar, header and views.

The theme is based on HaCasa Nova from [HaCasa](https://github.com/damianeickhoff/HaCasa) by Damian Eickhoff (MIT licensed).

## Requirements

- [card-mod](https://github.com/thomasloven/lovelace-card-mod) (available via HACS) for the glass effects.
- A background image at `/config/www/images/rooms/home.jpg` (served as `/local/images/rooms/home.jpg`). Edit the `url()` in the theme to use a different image.
- Optional: [ydkn dashboards](https://github.com/ydkn/home-assistant-dashboards) (HACS **Dashboard**) to load the Hanken Grotesk font. Without it the theme falls back to Roboto.

## Installation

### HACS

1. Make sure themes are enabled in `configuration.yaml`:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes
   ```

2. In HACS, open the menu → **Custom repositories**, add `https://github.com/ydkn/home-assistant-themes` with type **Theme**.
3. Download **ydkn** and restart Home Assistant (or run the `frontend.reload_themes` action).
4. Select **ydkn** in your profile under **Theme**.

### Manual

Copy [`themes/ydkn.yaml`](themes/ydkn.yaml) to `/config/themes/` and continue with step 3 above.

## License

[MIT](LICENSE)
