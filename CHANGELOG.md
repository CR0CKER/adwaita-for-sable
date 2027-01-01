# Changelog

## 0.4.12 (2027-01-01)

- Pointing at or dragging a panel's edge shows no accent line, only the resize pointer, as in GNOME's
  own apps. A handle reached with the keyboard still shows one.

## 0.4.11 (2027-01-01)

- The icons at the bottom of the room list (search, inbox, settings) are centred under it. While
  Sable shows its alert button there (an update, for example), they move back to the right.
- Resizing a panel (room list, members, threads, search, media, widgets, call chat) shows a 1px
  accent line on the panel's edge instead of an 8px bar. The area you can grab is as wide as before.
- A space banner's resize handle is back at the banner's bottom edge: 0.4.10's rule for the room
  list's handle also caught it and pushed it out of the banner.

## 0.4.10 (2026-11-25)

- The room list's resize handle runs down to the bottom of the window. It stopped above the bottom
  tool bar (account, search, notifications, settings), so its accent line looked cut short and the
  bottom part of the list's edge couldn't be dragged.

## 0.4.9 (2026-11-17)

- The presence dot in the account menu and its status submenu (Online, Away, Offline) sits in its
  ring again, centred in the icon column and on its label (#4). The menu's icon size reached the
  dot's own drawing, which spilled out of its ring, down and to the right.
- Header bar icons are one size: Sable draws Members, More options and the narrow layout's Back
  arrow at 24px, beside 20px neighbours; all are 20px now.

## 0.4.8 (2026-11-17)

- A profile with its own card colour is readable in the profile editor again (#2): on a dark card
  in the light theme, the biography and profile colour panel went white under white text and the
  avatar and banner buttons dark under dark text (on a light card in the dark theme, the buttons
  had the reverse problem). Inside such a card, panels, fields and buttons now follow the card's
  own text colour.
- The window's close button no longer covers other controls at small window sizes (#3): while
  settings are open, their own close is the only one in the corner (as with the integration
  manager); in the mobile layout the room list's header leaves room for it; and pages such as the
  inbox and the account page make room for it once they reach the window's corner (the inbox's
  "Bookmarks", the account page's profile card), but not in wider windows.
- Pages in the content panel move the window like header bars do (#3): the inbox's and similar
  pages' headers, and the account page's empty space, with their buttons and cards excluded. In
  the mobile layout these pages had nothing to drag.

## 0.4.7 (2026-11-17)

- An open thread's "Jump to original message" button no longer sits under the window's close button
  in the narrow layout (below 1124px), where the thread covers the timeline up to the window's top.
- Full-window dialogs (the integration manager) no longer show two close buttons in the corner:
  while one is open, the window's close button is hidden and the dialog's own close is the only one,
  as with the image viewer.

## 0.4.6 (2026-11-17)

- The profile popover (click an avatar in the timeline) no longer shows square corners around its
  rounded card: popover and card share libadwaita's 15px popover radius, with one outline (#1).
- A profile card's avatar shows a round keyboard focus ring instead of a rounded square.

## 0.4.5 (2026-11-16)

- The emoji picker's category column no longer takes the space rail's sidebar colour (Sable gives
  both, and the login cards' carousel, the class `rail`); the space rail's styling is now scoped to
  the sidebar.

## 0.4.4 (2026-11-16)

- The separator between the space rail and the room list no longer doubles in width next to the
  account button at fractional display scales.
- The image viewer's close button no longer sits under the window's close button: while the viewer
  is open, the window close is hidden.

## 0.4.3 (2026-11-16)

- Side panels in the wide layout (threads, media, widgets) also close with the sidebar icon; 0.4.2
  only changed the drawers of the narrow layout.

## 0.4.2 (2026-11-16)

- Side panels opened as drawers (narrow window) close with a sidebar icon (Phosphor's
  SidebarSimple, from Sable's own icon set) instead of a cross, so their button no longer looks
  like a second window close button.
- README: credits the icons the theme embeds (Adwaita's window close, Phosphor's SidebarSimple).

## 0.4.1 (2026-11-16)

- Fixed: in a narrow window (below Sable's 70.25rem / 1124px breakpoint) the room header's
  buttons ran under the close button, and side panels opened as drawers put their own close button
  under it too. Both header bars now leave room for it.

## 0.4.0 (2026-11-16)

- Distributed from GitHub releases. The theme isn't in Sable's theme catalogue (Sable doesn't accept
  AI-assisted contributions); the preview files and the catalogue's `fullThemeUrl` are gone.
- Fixed: with Sable's title bar on, the close button didn't respond to clicks since 0.2.0. The header
  bars' window-drag area covered it; a no-drag strip at the end of each header bar cuts it out.
- README: recommends turning on Settings → Desktop app → *Use Sable's title bar*.
- Rail tiles and bottom tools no longer move on hover (Sable nudges them 2px right and 3px up);
  GNOME buttons only change their tint.
- Media panel: the sticky month headings take the panel's colour instead of Sable's grey band.
- Docs: where to report Sable issues (Sable-next), and Ctrl+Q not quitting Sable 2.3.9 (#1919).

## 0.3.0 (2026-11-15)

- Threads, search, media and widgets panels: the room view's colour with a hairline, like the
  members panel.
- Timeline: hovering a message lifts it with libadwaita's 3% card hover, on a 12px rounded box
  inset from the timeline's edges, instead of a 7% edge-to-edge band.
- Fixed: the scrollbar fade replaced Sable's own transitions on elements with simpler selectors
  (switch knob, row and button hover fades, progress bars). It no longer overrides them.
- `scripts/build.py` rejects an accent that isn't a GNOME accent name or `#rrggbb`.
- Tests: `python3 -m unittest discover -s tests` checks the accent argument, that every `--adw-*`
  variable is declared and used, that `dist/` matches the sources, and the transition fix.
- Removed unused tokens and the Logseq printer in `scripts/accent.py`.

## 0.2.0 (2026-11-15)

- Window decoration: when Sable draws its own decoration, its title strip folds into the header bars.
  The only button is GNOME's round 24px close button, and the header bars move the window.
- Icons at 20px (sidebar, header bar, composer; 18px in menus), the optical size of GNOME's 16px
  symbolic icons for Sable's outline icons.
- Scrollbars: GTK overlay-style sliders without arrow buttons. They fade in while the pointer is over
  a scrollable area and fade out after it leaves.
- Members panel: the room view's colour, set off by a hairline.
- Space rail: libadwaita's secondary sidebar colour, with shade lines between the panes.
- Settings outline links are dim rows, not accent-coloured links.

## 0.1.0 (2026-11-15)

- First version for Sable 2.3.9: light and dark themes built from libadwaita 1.8, with a Files-style
  sidebar, flat header bars, libadwaita controls and menus, preferences-style settings, and Adwaita
  Sans/Mono.
