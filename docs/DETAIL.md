# Fonts & wallpaper

Give DeepSeek Harness your own typography and a wallpaper behind the whole app.
The entry sits in the left sidebar ("Fonts & wallpaper"); everything previews
live and is written to the current profile only when you change it.

![The Fonts & wallpaper panel over an active global wallpaper](preview.svg)

## Per-area fonts

Three areas, each with a **Latin** and a **CJK** family:

| Area | Covers |
|---|---|
| Interface | the app shell: sidebar, headers, settings |
| Conversation | chat bubbles and the composer |
| Code | code blocks, terminals, monospace surfaces |

- Pick from the machine's installed fonts — the list reads the Windows font
  registry and font directories (1,200+ faces, searchable) and every row
  previews in its own face.
- Two fonts ship built-in so fresh machines have something nice from the
  first start: **霞鹜文楷 GB 屏幕阅读版** and **意紫 (Yozai)** — both OFL,
  subset to GB2312 + Latin. If you have the real fonts installed, those are
  used instead.
- Toggles: brand title follows the interface font; the composer follows the
  conversation font; the terminal follows the code font.
- Changes apply instantly through one package-owned stylesheet; disabling the
  plugin restores the built-in font stack. Font size settings stay effective.

## Global wallpaper

![The three preset wallpapers behind the app at different overlay opacities](gallery-mock.svg)

- Source: a **local image** (compressed to a ≤2000px-edge JPEG and stored with
  the plugin config on this machine) or a **URL** (re-fetched when the page
  loads).
- **Opacity slider, live**: the whole UI (sidebar, conversation, panels) stays
  readable over the artwork; the setting persists across restarts.
- Three preset wallpapers are bundled and pickable from the panel.
- Everything stays local: font lists read the machine's registry only; local
  wallpaper images never leave this machine.

## Notes

- The panel covers the "Settings → General → Font" input while the plugin is
  enabled (the per-area model is richer); font *sizes* still come from settings.
- Leaving the plugin enabled with empty font fields falls back to the built-in
  stack, per area.
