[Portfolio](https://github.com/osirisnasbre)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# Liquid Glass for Spotify

A Spicetify theme for Spotify Desktop on Linux. The library, browsing area and player share one rounded surface. The title bar keeps the current track centered even when another playlist is open.

## Two versions of one wallpaper

The *Sálvia Polar* wallpaper has silver tones and sage-green reflections. A narrow outer margin shows the sharp image. Inside the player, a pre-blurred version sits behind the text and album art.

| Element | Treatment |
| --- | --- |
| Library and player | Shared translucent background with thin dividers |
| Playlist header | Live blur over scrolling artwork |
| Playback controls | White play button and Spotify green for active states |

Pre-rendering the large background keeps the live blur limited to smaller areas. The title bar and playlist header rely on Spotify's desktop layout, so client updates can change their positioning.

**Tested on Linux** · Spotify Desktop 1.3.8.620 and Spicetify CLI 2.46.7 · CSS, JavaScript and WebP
