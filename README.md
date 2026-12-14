[Portfolio](https://github.com/osirisnasbre)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# Liquid Glass for Spotify

A Spicetify theme for Spotify Desktop on Linux. I brought the library, browsing area and player into a single rounded panel. A narrow strip of wallpaper frames the window, and the title bar keeps the current track centered while you browse a different album or playlist.

## Building the glass effect

The *Sálvia Polar* wallpaper combines silver tones with sage-green reflections. I prepared two WebP versions of the same image so the interface can show a sharp outer frame and a softer background behind text.

| Surface | Rendering choice |
| --- | --- |
| Outer margin | A sharp 1920 × 1096 image preserves the wallpaper detail. |
| Library and player | A pre-blurred 960 × 548 image sits behind the controls. |
| Playlist header | Live blur follows the artwork moving underneath as you scroll. |

The wallpaper stays still during scrolling, so the client can reuse the pre-blurred image across the largest surface. The smaller playlist header needs different treatment because each row that passes underneath changes what should be visible through it.

## Browsing and playback

Thin dividers mark the boundaries between panes, with a 14-pixel radius around the outer panel. White and pale gray keep labels and secondary icons legible. Play buttons remain white and active controls retain Spotify green.

JavaScript integrates the title bar with the desktop client's window controls. The track name stays in the center, with the Spotify icon on the left and minimize, maximize, restore and close controls on the right.

## Optional KDE integration

On KDE Plasma, a separate window helper supports dragging from the title bar and resizing from all four edges and corners. A KWin effect rounds the window while it floats and removes the rounding when it is maximized, tiled or full-screen.

The translucent appearance comes from artwork inside Spotify. The desktop behind the window stays hidden. Client updates can change the internal layout and CSS selectors, so the title bar, context menus and scrolling headers need to be checked again after an update.

**Tested on Linux** · Spotify Desktop 1.3.8.620 and Spicetify CLI 2.46.7 · CSS, JavaScript and WebP
