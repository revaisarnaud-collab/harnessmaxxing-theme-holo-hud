# Holo HUD theme for Harness Maxxing

A futuristic holographic HUD for [Harness Maxxing](https://harness-maxxing.com): deep blue-black glass, a cyan hologram
accent, amber alerts and beveled corners. The interface reacts to what you do: cards light up under the mouse, the
message box powers on when you type, the active page glows, unread badges shine like signal lights.

![Holo HUD for Harness Maxxing](images/banner.webp)

## Install

Ask Harness in any session:

> Install the theme https://github.com/revaisarnaud-collab/harnessmaxxing-theme-holo-hud

or from the server:

```bash
git clone --depth 1 https://github.com/revaisarnaud-collab/harnessmaxxing-theme-holo-hud /tmp/holo-hud
maxxing themes check /tmp/holo-hud
maxxing themes install /tmp/holo-hud
```

Then pick **Holo HUD** in Settings -> Appearance -> Theme.

## Settings for the dynamic effects

1. **Settings -> Appearance -> Theme**: pick **Holo HUD**.
2. **Settings -> Appearance -> Options of Holo HUD -> Advanced CSS**: on. All the effects below come from it; with it
   off you keep the colors, the glows of the shadows and the logo.
3. **Settings -> Alerts -> Pulsing badge**: on. Unread badges then pulse like signal lights (a built-in Harness
   animation, combined with the theme's glow).
4. **After a Harness update**: Harness switches the advanced CSS off by itself when the interface's CSS changed
   (Settings -> Appearance shows "Switched off"). Click the button there, or ask Harness *"check the advanced CSS of my
   Holo HUD theme"*: it looks at the pages with the new version and switches it back on.

![Advanced CSS switch](images/appearance.webp)
![Pulsing badge](images/notifications.webp)

## What it sets

**Colors (values only, they never break):** blue-black surfaces from the frame to the menus, cyan accent `oklch(0.84 0.15 200)`,
cyan hover and selection, amber warnings, mint success, red errors, cyan-tinted borders and fields, cyan glow shadows,
stronger glass blur. Dark mode only. Sora interface font, Martian Mono for code. Its own logo: the Harness robot as a
cyan hologram.

**Advanced CSS (about 3 KB, visual only, nothing hidden or moved):**
- beveled corners on panels, cards, buttons and dialogs (Chrome / Edge 139+; other browsers get near-square corners);
- page titles in spaced capitals with a cyan glow, faint scan lines on the main panel;
- the active page framed in the sidebar with a glowing icon; four corner brackets and a thin light line on the sidebar;
- dashboard cards light up on hover; the message box powers on (cyan rim and halo) when you click in it;
- your messages get a cyan edge, Claude's answers a grey one;
- keyboard focus as a cyan beveled outline with a halo; glowing count badges; fixed-width digits on counters;
- cyan text selection, scrollbars and caret.

![A session](images/session.webp)

Screenshots are taken in presentation mode: no real data.

## License

MIT
