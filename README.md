[Portfolio](https://github.com/osirisnasbre)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# Liquid Glass for Spotify

Liquid Glass is a Spicetify theme for Spotify Desktop on Linux. I brought the library, browsing area and player into a single rounded surface, framed it with a narrow strip of wallpaper and added a title bar that follows the song in playback. A separate integration lets the window participate in KDE Plasma's desktop controls.

The design started with an everyday listening habit. I often start an album, open a different artist's page and search through a playlist while the original record keeps playing. At that point the largest artwork on screen can belong to a completely different release. I wanted the interface to answer two questions at a glance. What am I looking at, and what am I hearing?

The center of the title bar belongs to the playing track. The browsing area remains free to follow the current selection. Album covers keep their original colors. The glass treatment is strongest around the edges and behind the interface, where it helps separate those regions without tinting the artwork itself.

<table>
<tr>
<td width="33%" valign="top"><strong>Environment</strong><br>Spotify Desktop</td>
<td width="33%" valign="top"><strong>Focus</strong><br>Spicetify theme</td>
<td width="33%" valign="top"><strong>Highlight</strong><br>KDE integration</td>
</tr>
</table>

![Spotify artist page with glass playback controls and the Popular track list](assets/previews/artist-controls.png)

*The play, shuffle and follow controls sit directly over the glass surface on the artist page.*

<details>
<summary><strong>Contents</strong></summary>

1. [Implementation](#implementation)
1. [A listening session in the finished layout](#a-listening-session-in-the-finished-layout)
1. [How the glass is rendered](#how-the-glass-is-rendered)
1. [A title bar that behaves like part of the window](#a-title-bar-that-behaves-like-part-of-the-window)
1. [Optional integration with KDE Plasma](#optional-integration-with-kde-plasma)
1. [Compatibility and review after an update](#compatibility-and-review-after-an-update)

</details>

## Implementation

| Technology | Role |
| --- | --- |
| CSS and Spicetify | The stylesheet shapes the library, player and navigation surfaces. The INI palette supplies text, highlight and background colors. |
| JavaScript | The custom title bar follows playback and handles clicks, dragging and window controls. |
| Python and C++ | On KDE, an optional Python helper forwards move and resize requests to X11. A separate C++ effect rounds the window corners in KWin. |

## A listening session in the finished layout

### Finding a recording

The top bar places a green Spotify icon on the left and the window controls on the right. The search field uses a 36-pixel height and ten-pixel corner radius. The Home icon measures 20 pixels, and the Browse action has a thin divider. The vertical space above and below the field stays balanced. When the interface collapses into a smaller layout, the icon can remain centered without carrying the spacing of the expanded search field.

In the expanded view, the search results drop down over the main panel. That introduces another visual boundary. If the dropdown has a very different color from the field, it can look detached from the action that opened it. The theme gives the dropdown the same family of surfaces as the surrounding controls. A related treatment appears in the smaller filter fields inside the library and playlists.

Those fields serve different purposes. Global search can take the listener to another part of the catalog. A library filter narrows the collection already in view. Keeping the two controls in their usual locations preserves that distinction while their typography and corners identify both as text inputs.

### Browsing while music continues

When a track begins, the title bar can show the artist and track together. I can navigate elsewhere and still read the song without returning to the album or looking for the player at the bottom of the window. During playback, the script takes the artist from the track metadata and can fall back to the album artist. If it has a title without an artist, the title can stand on its own.

The script listens for track changes and transitions between play and pause. With the player available but playback paused, the title returns to Spotify. This avoids leaving an inactive track displayed as if it were still playing. If the player interface is unavailable, the script can consult the document title and use the application name when the page supplies no useful label.

One subtle case is opening a playlist whose cover and heading occupy almost the full center of the window. As the listener scrolls, the playlist controls move into a compact header. The title bar above it continues to identify the playing song. The two regions can show different information at once without duplicating large artwork or making the playlist heading compete with the artist name.

### Moving between menus

A context menu has to stand out over both a dark list of tracks and a bright album cover. The difficulty becomes more visible when opening a submenu. If the first panel is frosted but the next is nearly opaque, the second panel can feel like a separate dialog. If both are too transparent, labels in the underlying playlist can interfere with the menu text.

The theme gives each level the same background treatment through a dedicated CSS layer. Text, keyboard hints and icons can sit above that layer. The visual treatment carries into tooltips, the credits dialog, the edit-details dialog and controls on the settings page. These views appear for different reasons, but each needs a clear edge against the page underneath.

## How the glass is rendered

The *Sálvia Polar* wallpaper combines a silver base with sage-green reflections. There are two prepared WebP versions of that artwork. They let the player show a narrow, sharply detailed outer margin and a much softer interior. The blur inside the large panel is already present in the image. The desktop behind Spotify stays hidden.

| Surface | Source | What changes during use |
| --- | --- | --- |
| Outer margin | Sharp 1920 × 1096 wallpaper | The visible crop follows the window. |
| Main panel and player | Softened 960 × 548 wallpaper | Controls and content move over the background. |
| Playlist header | Live backdrop blur | Artwork and track rows pass underneath it. |
| Context menus | A separate layer at each level | The backdrop depends on the menu's location. |

### Why two image sizes work

The outer strip can reveal a small highlight or a distinct edge from the wallpaper. Reducing that image too aggressively makes the boundary look soft. Inside the glass, those small features are deliberately suppressed. The interior image can therefore use half the width and height while retaining the broad changes in tone that make the two surfaces feel related.

Halving both dimensions leaves a quarter of the original pixel count. That is a property of the two images, not a measured improvement in application speed. The client still has to decode the artwork, draw text, display album covers and composite the window. The useful change is that the largest surface no longer needs to sample and blur everything behind it again as the interface changes.

The earlier version used a single 3300 × 1884 JPEG embedded in the stylesheet. Moving to a sharp WebP and a separate blurred image made the two responsibilities explicit. The outer image carries the detail. The interior carries the color and light. This also makes it easier to judge a new wallpaper. I can inspect the border and reading surface separately before deciding whether the pair belongs together.

### Where live blur earns its cost

The playlist header presents a different problem. A static image would show exactly the same background at the start of a playlist and halfway through it. It could imitate the tint of the main panel, but it could never react to a bright cover moving behind the controls. This is one of the smaller places where I kept a live backdrop filter.

In the scrolled state, the header needs access to the content beneath it. I adjusted the containment rule there so the backdrop can contribute to the effect. On the Home page, a dark overlay behind the sticky filter strip could obscure the same relationship. Removing that layer allowed the frosted treatment to remain visible as the page moved.

Sidebars bring a different constraint. A menu opened from a sidebar may need to extend beyond the sidebar's boundaries. Applying a broad containment rule to improve isolation can interfere with those overlays. The theme uses style containment in that area and leaves room for controls that need to cross the edge of their parent.

### The outer silhouette

The library, player and browsing area meet at thin, one-pixel dividers. The outer panel has a 14-pixel radius. Giving the whole surface one outline keeps the corners of neighboring panels from forming little openings at their intersections. The wallpaper appears at the perimeter, and the dividers do the work of marking changes in function inside it.

White labels and pale gray secondary icons sit over the darker surface. Play buttons remain white, and Spotify green continues to identify active controls. An adjustment to the wallpaper can change the atmosphere of the entire window, so I check the contrast of the smaller secondary labels as well as the large headings. A title can remain easy to read even after a quieter control has become hard to find.

## A title bar that behaves like part of the window

CSS determines how the title bar looks. JavaScript handles the parts that depend on the current track, the desktop client's window state and the lifecycle of Spotify's interface. The script builds the bar, mounts it into the appropriate container and updates the label when playback changes. It compares the new value with the visible text before replacing it.

The player and the rest of the interface do not always become available at the same moment. The title update logic can wait for the player and subscribe once it is ready. It also observes relevant changes to the page title. This matters during startup, when the window may already be visible while the application is still bringing its controls into place.

### Maximize and restore

The right side groups minimize, maximize or restore, and close. Maximize and restore occupy the same position because the current state of the window determines which action makes sense. The integration uses Spotify Desktop's window-state interface so the button can follow a state change initiated outside the title bar as well as one triggered by clicking it.

For example, consider maximizing the window through a desktop shortcut. The next click on the title-bar button should restore the window. A button that remembered only its own last click would have insufficient information to make that choice. Tracking the window state keeps the control meaningful across those two ways of interacting.

Spotify's native menu is another boundary between the desktop client and the custom interface. The script synchronizes the title-bar height used for menu placement. That helps the native menu open in a position that corresponds to the visible control after the layout changes.

## Optional integration with KDE Plasma

The standalone theme is responsible for the artwork and controls inside Spotify. My KDE setup also removes the external decoration from the window. That makes the integrated title bar the visible place to move the window and places a greater responsibility on the edges. The user still needs to be able to drag, resize and restore the application.

The desktop helper passes movement and resize requests to the window manager through the X11 interface used by the tested Spotify client. The Plasma session runs on Wayland, with the client using XWayland. The helper supports each of the four edges and the four corner directions. A KWin rule handles the external decoration, while a separate native effect handles the outside corners.

### Distinguishing a click from a drag

A mouse press on a draggable surface can begin several actions. It may be a single click, the first half of a double click or the beginning of a drag. Starting a window move immediately would make it easy to shift the application by accident. On the outer surface, the script watches the distance traveled from the initial press and waits until the movement reaches four pixels before requesting a move.

If the user releases the button or the window loses focus, the temporary listeners are removed. A double click on the outer surface can toggle the maximized state. The handler also checks that the event originated on the surface itself. That distinction matters when controls sit inside a region that otherwise accepts window gestures.

### Floating and tiled windows

The inner panel and the actual edge of the desktop window have separate shapes. The first belongs to the Spotify interface. The second belongs to the compositor. In a floating window, the KWin effect rounds the outside corners so the frame looks finished against the desktop.

When the window is maximized, tiled or in full screen, the effect removes that rounding. Square outer edges make sense when two windows meet or the application reaches the physical edge of the display. The internal glass panel can keep its own inset appearance in either arrangement.

## Compatibility and review after an update

The current theme revision was tested with Spotify Desktop **1.3.8.620** and Spicetify CLI **2.46.7** on Linux. The earlier revision targeted Spotify Desktop **1.2.96.518** with Spicetify **2.46.4**. The optional window integration was exercised on KDE Plasma with KWin **6.8.3**. Those are specific combinations for which the project records exist.

The theme relies on the desktop client's internal page structure. A selector can stop matching after an update while the rest of the interface still looks familiar. I use a short sequence of interactions to distinguish which layer needs attention.

1. **Start a song, navigate to another artist and pause playback.** The title should follow the player and return to the application name when paused. A stale track points toward the playback binding or the title element.
2. **Scroll a playlist and return to Home.** The compact playlist header and the filter strip should remain readable over moving content. A dark block appearing in just one view points toward that view's background rules.
3. **Open a context menu and a submenu beside a panel boundary.** Both should share the same treatment, and the outer panel should leave space for the second menu.
4. **Move, resize, tile and restore the application.** The outside corners and maximize control should follow the desktop state. These checks exercise the optional window integration separately from the theme colors.

This separation also defines what the project can change. A CSS rule can alter whether a control is visible in a particular view. It cannot determine what the Spotify service permits or which files the client stores. The project focuses on how the desktop interface looks and behaves while listening and browsing.

**Implementation** · Spicetify, CSS, JavaScript and WebP, with optional Python and C++ components for KDE Plasma
