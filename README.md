# Stage Manager for Linux (GNOME 51 fork)

A macOS Stage Manager–style window manager for GNOME Shell 51, with a cleaner,
more macOS-like look than upstream.

**This fork's focus: put the window forward, not the container.** The original
draws each stage as a dark frosted pill; this fork removes that plate entirely,
so what you see is the window preview itself with a hairline edge and a soft
shadow. The app icon row hangs off the thumbnail's bottom-left corner
(macOS's badge placement) and tracks that corner through the 3D tilt, while
hovering zooms only the thumbnail.

Group windows into stages: only one group is on screen at a time, the rest wait
as stacked thumbnail cards in a sidebar at the screen edge. Click a card to swap
stages. Also supports per-app mode, workspace mode, the Arc carousel layout,
bell-curve hover animations and 3D perspective — all inherited from upstream.

> **This is a personal fork.** The original extension is
> [Stage Manager](https://github.com/itsDigvijaysing/gnome-stage-manager) by
> [Digvijaysing Rajput (itsDigvijaysing)](https://github.com/itsDigvijaysing)
> and the other contributors listed in [AUTHORS.md](AUTHORS.md). All credit for
> the original work is theirs. This fork targets GNOME Shell 51 and reworks
> how the cards look — see
> [What this fork changes](#what-this-fork-changes). It is not affiliated with,
> nor endorsed by, the original author.

- Original project: [itsDigvijaysing/gnome-stage-manager](https://github.com/itsDigvijaysing/gnome-stage-manager)
- Original demo: https://youtu.be/8fnFvYaxUMo
- Upstream on GNOME Extensions: https://extensions.gnome.org/extension/9528/stage-manager/
- License: GPL-3.0-or-later (see [LICENSE](LICENSE))

![Stage Manager in this fork](assets/fork-sidebar.png)

*No dark plates — just the window previews, with their app icons hanging off the
bottom-left corner.*

## What this fork changes

Everything below is on top of upstream 2.1.1. The fork exists to make the
sidebar read like macOS Stage Manager rather than a floating panel, and to make
it usable under GNOME Shell 51.

### Look and feel

- **No dark plate behind the cards.** The card, thumbnail-layer and hover-preview
  backgrounds are transparent. A hairline border and a soft drop shadow keep each
  card readable, but there is no slab behind the window any more.
- **Floating thumbnails.** Each thumbnail layer casts its own two-layer shadow —
  a tight contact shadow under the edge plus a wider downward ambient one — so
  the previews sit off the desktop the way macOS windows do (and the shadow
  deepens slightly on hover).
- **Fully opaque cards and icons.** `CARD_REST_OPACITY` went from 190 to 255, so
  windows no longer look washed out at rest.
- **App icon row on the thumbnail's bottom-left corner.** The thumbnail's
  bottom-left tip lands on the centre of the first icon and the row tiles to the
  right, instead of a centred strip below the preview. The row lives in the
  thumbnail's actor tree so it tracks the tilted corner, and is counter-rotated
  so the icons stay upright.
- **Adjustable icon size** — a new *App Icon Size* setting (12–48 px) under
  Preferences → Behavior → Sidebar Content. It applies live, without a restart,
  and greys out when *Show App Icons* is off.
- **Hover only zooms the thumbnail.** The bell-curve scale and the 3D tilt moved
  from the whole card onto the thumbnail, so the card frame and the icon row stay
  perfectly still while the window preview responds.
- **Click launches the window out of its card.** Pressing a card squishes the
  thumbnail and releasing springs it back (`EASE_OUT_BACK`); the clicked
  window's live clone then zooms from the card to its own frame in 300 ms
  (`EASE_OUT_QUINT`), the macOS Stage Manager gesture. A window that is still
  on screen is tucked away (minimized with mutter's effect skipped) for the
  flight so the clone is the only copy visible, then restored on landing.
- **Thumbnails animate in and out.** A window that opens gets a new card that
  slides in from the panel edge while fading up, its thumbnail popping from
  0.9× with a springy `EASE_OUT_BACK` overshoot. A window that closes leaves a
  ghost card that collapses toward the panel edge (scale 0.86, `EASE_IN_CUBIC`,
  220 ms) instead of blinking out; cards that were merely rebuilt are swapped
  silently with no ghost at all. Cards whose slot shifts because a neighbour
  came or went glide from their old position to the new one (FLIP via the
  layout pass's `notify::y`/`notify::x`, 300 ms `EASE_OUT_QUINT`).
- **Groups-mode stage swap, the macOS way.** Clicking a stage card shrinks the
  outgoing stage's windows back into their own card in the sidebar (240 ms,
  ease-in) while the incoming stage's windows zoom out of the clicked card —
  the front one first, the rest staggered 40 ms — and each is restored as its
  clone lands. Swaps started any other way (dock unminimize, shortcut,
  maximize promotion) keep the plain minimize/restore path.
- **Icon drop shadow** — an *Icon Shadow* switch puts a soft shadow under the app
  icons so they stay legible over bright wallpapers.
- **Smoothed thumbnails.** A window clone samples its texture with
  nearest-neighbour, which leaves the window's own straight edges jagged at a
  non-integer scale. Clones are rendered through an offscreen buffer
  (`ClutterOffscreenRedirect.ALWAYS`) so Cogl resamples them with linear
  filtering instead.
- **Cards are centred** on the edge rather than pinned to the top (left and right
  columns) or the left (bottom strip).

### Behaviour

- **New windows fade in one at a time.** Only the card holding a window that just
  joined animates. Before, every refresh — which fires on each focus change —
  replayed the entrance animation on every card.
- **Clicking a card flies the window in from the card.** mutter can only restore
  a window from its dock icon, so the flight is drawn by the extension: a live
  clone of the window starts at the card's rectangle and eases to the window's
  real position, then the real window is revealed with mutter's restore effect
  suppressed, so the animation never plays twice. The clone lands at the window
  actor's own position and size (stage pixels, CSD shadow margins included),
  not at the logical frame rect: native apps used to jump a shadow-margin away
  when the real window took over, while X11 windows were unaffected. Only
  windows that were actually minimized fly in — one that was merely behind
  another just comes forward.
- **Windows fade in and out.** A new window's card fades in; a closed window's
  card fades out before being destroyed instead of vanishing between frames.
- **No Workspace headings** in All Windows mode. The cards stand on their own.
- **Proximity reveal everywhere.** The sidebar is revealed by parking the
  pointer at the screen edge for *Edge Trigger Delay* milliseconds, in fullscreen
  and over maximized windows too. (An edge-bump gesture was tried and disabled —
  see [Known issues](#known-issues).)

### Window restore animation

- **Window Restore Animation** under Behaviour → Sidebar Content picks what
  happens when a window comes forward: *Always*, *Minimized windows only*
  (default) or *Never*. The curve and duration are mutter's own and follow the
  desktop's Reduce Animation switch; the setting only decides whether the effect
  plays (`Main.wm.skipNextEffect()`).

### Platform

- **GNOME Shell 51 only** (`shell-version: ["51"]`), maintained against the 51 API.

### Configuration is translated

- **Simplified Chinese localization** of the whole preferences UI and the schema
  summaries, in `po/zh_CN.po`.
- `make build` now compiles `po/*.po` into `src/locale/<lang>/LC_MESSAGES/`.
  This matters: GNOME's `ExtensionBase.initTranslations()` only looks in
  `<extension>/locale`, and neither `install` nor `pack` shipped that directory
  before — so translations could never load, even with a `.po` present.

### Build and test

- `make pack` falls back to `bsdtar` when `zip` is not installed.
- `make test` works from paths containing non-ASCII characters (the test harness
  used `import.meta.url`'s percent-encoded path).

## Changelog

### 2026-12-19

- **Rapid clicks no longer strand a duplicate window.** Clicking the same card
  repeatedly used to start a second flight while the first clone was still in
  the air; the new clone replaced `_flyInClone` and the old one stayed on
  screen forever. A window already in flight is now ignored, every clone is
  tracked in one set so any cleanup path can find it, a clone only removes
  itself when its animation ends, and cancelling a flight restores the window
  it was carrying.
- **Floating thumbnails.** Every thumbnail layer now casts a two-layer shadow —
  a tight contact shadow plus a wider ambient one — so the previews sit off the
  desktop like macOS windows instead of lying flat against it.
- **App icon badge.** The icon row moved inside the thumbnail's actor tree, so it
  follows the bottom-left corner through the 3D tilt and the hover zoom, and is
  counter-rotated to stay upright. The body is padded by half an icon so the
  overhang is still clickable; the badge sits a quarter icon further right than
  the bare corner. Fixes the icon row being clipped and pointing the wrong way.
- **Card press feedback.** Pressing a card squishes its thumbnail to 0.94× and
  releasing springs it back (`EASE_OUT_BACK`).
- **Window flies out of its card.** The clicked window's live clone zooms from
  the card to its own frame in 300 ms (`EASE_OUT_QUINT`) — the macOS Stage
  Manager gesture. A window still on screen is tucked away for the flight
  (minimized, mutter's effect skipped), then restored when the clone lands.
- **Thumbnails animate in and out.** A new card slides in from the panel edge
  with a springy 0.9× → 1 pop; a closed window's card collapses toward the edge
  and fades (220 ms) instead of blinking out; and cards whose slot shifts glide
  to the new position (FLIP, 300 ms `EASE_OUT_QUINT`).
- **Groups-mode stage swap.** Clicking a stage card shrinks the outgoing
  stage's windows into their card while the incoming stage's windows zoom out
  of the clicked card, staggered 40 ms, each restored as its clone lands.
- **No jump at the end of the fly-in.** The clone's landing point now uses the
  window actor's own transformed position and size, so client-side-decoration
  windows (which carry an invisible shadow margin) no longer shift at the end.
- **Thumbnails are cropped to the window content**, dropping the CSD shadow
  margin that had made the preview look framed by a wide empty border.
- **Chinese name** is 台前调度 in the localized UI.

## Known issues

These are the rough edges found while building and using the fork. **None of
them are fixed.** Read the first one before relying on the fullscreen/maximized
behaviour.

### The edge-bump ("strike") reveal is disabled

An earlier revision tried to make the sidebar come back in fullscreen and with
maximized windows only when the pointer was *flicked* into the screen edge
(Dash-to-Dock style). It never worked reliably:

- **Maximizing emits no `size-change` signal.** The window's geometry does not
  change — only its state — so the sidebar never learned that a maximized window
  now owned its area, and the strike listener was never installed. Fullscreen
  worked because mutter emits `in-fullscreen-changed`; maximize had no such
  signal. Watching `notify::maximized-horizontally` / `-vertically` per window
  was added as a workaround, but it is fragile.
- **The listener kept losing its handlers.** `connectObject(this)` shares one
  owner across every handler installed on `global.stage`; a single
  `disconnectObject(this)` from unrelated drag code silently removed the strike
  listener too. Giving it its own owner helped, but the same trap is easy to hit
  again.
- **Three interacting thresholds were impossible to tune sanely.** Distance,
  minimum speed and reaction window fought each other: a short window paired
  with a long distance made the gesture physically unreachable, while a long
  window made any slow drift register.

**Current behaviour:** the whole feature is parked behind a flag. `_strikeOnly()`
and `_fullscreen_hidden()` return `false` unconditionally and `_armBumpWatch()`
returns immediately, so **fullscreen and maximized windows use the same
proximity reveal as everything else** — park the pointer at the edge for
`edge-trigger-delay` milliseconds and the sidebar slides in. The implementation
is still in the source, so it can be re-armed by restoring those three
functions.

The related settings (*Reveal in Fullscreen on Edge Bump*, bump distance, speed
and reaction window) are still present in Preferences but **have no effect**
while the feature is parked.

### JS changes need a shell restart

GNOME 51 imports `extension.js` once per process (`await import(...)`, with the
comment *"Extensions can only be imported once"*) and hard-codes
`ReloadExtension` to `NOT_SUPPORTED`. Disabling and re-enabling the extension
does **not** pick up code changes — only `stylesheet.css` reloads. Log out and
back in on Wayland. The same applies to a newly installed extension's UUID,
which is only discovered at startup. This cost several rounds of "it didn't
change anything" while building the fork.

### Other rough edges

- **Icon row placement is hard-coded** to the thumbnail's bottom-left corner.
  Right-edge and bottom-strip panel positions are not specially handled, so the
  row keeps the same corner there rather than mirroring.
- **The extension UUID changed** to `stage-manager-51@hutao75` for this fork, so
  it can coexist with the upstream extension. The settings schema is unchanged,
  so preferences carry over.
- **`shell-version` lists both `50` and `51`.** The code targets 51, but the
  `shexli` checker used by extensions.gnome.org rejects any version above 50 as
  "implausible future release"; listing 50 as well keeps the package acceptable
  to it. This is a workaround for the validator, not a claim of 50 support.
- **`expose/` is a separate, unbuilt experiment.** The `expose/` directory is an
  Exposé-style overview extension that the Makefile does not build or install.
  Its `shell-version` was bumped to 51 for consistency but it has not been
  tested.

## Testing

```bash
make build     # compile schemas + translations
make test      # 242 offline logic tests, needs node
make install   # copy into ~/.local/share/gnome-shell/extensions
make pack      # build a zip for extensions.gnome.org
```

The test suite covers the group state machine, workspace bookkeeping and the
show/hide state without needing a running shell. Anything that needs real
Clutter — actor layout, hit-testing, window clones — still needs a manual pass.

## What's New in 2.1.1

- **Arc layout honours Show on Empty Desktop**: the carousel comes up when every window on the workspace is minimized, as the Stack sidebar already did.
- **No more empty card from the desktop icons**: the desktop-icons window could join a stage before it became the desktop and then show as a blank card.

## What's New in 2.1.0

- **Click the desktop** to park the current stage, like clicking the wallpaper on macOS.
- **The sidebar steps aside** while a window covers it, so that window stays fully clickable.
- **Stages survive the lock screen** and come back exactly as you left them.
- **Optional Show Desktop shortcut.**
- **Arc layout**: one card per window that you group by dragging, plus new hover, overview and visibility options.
- **Many fixes**: closing a minimized window, minimizing or restoring during a workspace switch, dragging files from desktop icons, auto-hide, "Always on Visible Workspace" windows, and maximize-to-workspace with Ubuntu's tiling assistant.
- **Lighter on the GPU**: a hidden sidebar no longer draws, thumbnails are live clones instead of full-size snapshots, and card shadows are smaller.

## Features

- **Stage Manager Groups**: Windows you use together stay grouped. Only the active group is visible; inactive groups appear as stacked thumbnail cards in a sidebar (left, right, or a bottom strip).
- **One-Click Swap**: Click any sidebar card to swap stages. The active group minimizes, the clicked group comes to the foreground.
- **4 Sidebar Modes**: Groups (Stage Manager swap), Apps (per-app focus), Workspaces (switch workspaces), All Windows (every window on every workspace).
- **Click the Desktop**: In Groups mode, clicking the empty desktop parks the current stage as one card, like clicking the wallpaper on macOS. Dragging a file from the desktop icons onto a window does not.
- **Stages Stay Whole**: Restoring a window from the dock or alt-tab brings its whole stage forward instead of pulling that one window out of it.
- **Survives the Lock Screen**: Locking and unlocking keeps your stages, Arc groups and maximized-window origins.
- **Arc Layout**: An alternate sidebar built as a stacked-paper carousel on the left, right, or bottom edge: one card per window that you group by dragging, hover to fan a group out, momentum scrolling, right-click to split a group, an optional persistent mode, and its own keyboard shortcuts.
- **Drag-to-Merge Apps**: In Apps mode (Stack layout), drag one app card onto another to combine them into a single card; a thumbnail follows the pointer while you drag. Right-click a merged card to split it back apart. Independent of Arc Layout's own grouping.
- **Keyboard Shortcuts**: Optional shortcuts to reveal or hide the sidebar and to show the desktop, without moving the mouse to the screen edge. Set them in Preferences → Behavior → Shortcuts; they apply immediately.
- **Maximize Behaviour**: What maximizing a window does. Options are nothing (default), move it to a new empty workspace, or give it a stage of its own with its former stage-mates parked as a card (Stack layout + Groups mode). Only a full maximize counts, not edge tiling. Unmaximizing always returns the window.
- **Bell-Curve Hover Animation**: Hovered card scales up smoothly; only 1-2 neighbors are affected (tight sigma).
- **3D Perspective**: Cards have a configurable Y-axis rotation for a natural depth look, consistent direction for all cards.
- **Stacked Thumbnails**: Groups with multiple windows show fanned-out card stacks with visible back layers, scaled so the stack always fits the sidebar.
- **Live Thumbnails**: Cards are live views of their windows, minimized ones included, and cost no extra memory. A window with nothing to show falls back to its app icon.
- **Window Count Badge**: Optional badge showing how many windows are in each group.
- **Live Previews**: Hover a card to see a larger preview of all windows in the group, tiled vertically.
- **Transparent Sidebar**: No dark bar; each card has its own frosted-glass pill background, and the space beside the card column passes clicks straight through to the window underneath (gaps between cards stay part of the column, so it can scroll).
- **Adaptive Cards**: Thumbnails take their size from the sidebar width and their shape from the window they show, so they fit any display density and any window aspect.
- **Auto-hide**: Off by default (macOS behavior). The sidebar stays up, but steps aside while a window covers its area so that window stays fully clickable; move the pointer to the screen edge to bring it back. Turn auto-hide on for hover-to-reveal only.
- **Fullscreen Aware**: The sidebar hides instantly when any window goes fullscreen.
- **Reduced Motion**: Both layouts skip their animations when GNOME's *Reduce Animation* accessibility setting is on.
- **App Icons**: Each card shows app icons below the thumbnail.

![Stage Manager Settings](assets/settings.png)

## Screenshots

![The sidebar on its own](assets/sidebar_only.png)

## Requirements

- GNOME Shell 51 (targets the 51 API)
- Wayland or X11

## Installation

### From GNOME Extensions

1. Visit [extensions.gnome.org](https://extensions.gnome.org/) and search for **Stage Manager**
2. Toggle the switch to install

### From Extension Manager App

1. Open **Extension Manager** (install from Flathub if needed)
2. Search for "Stage Manager"
3. Click Install

### From Zip File

```bash
make pack
gnome-extensions install dist/stage-manager-51@hutao75.shell-extension.zip
```

Then **log out and log back in** (required on Wayland).

### From Source

```bash
git clone https://github.com/itsdigvijaysing/gnome-stage-manager.git
cd gnome-stage-manager
make install
```

Then **log out and log back in** (required on Wayland). GNOME Shell loads extension code only when it starts, so every update needs a new login too.

### Enable the Extension

```bash
gnome-extensions enable stage-manager-51@hutao75
```

Or use the **Extension Manager** app to toggle it on.

## Development

```bash
make install   # copy into ~/.local/share/gnome-shell/extensions (then log out/in)
make test      # offline logic tests (needs node); see tests/README.md
make pack      # build dist/<uuid>.shell-extension.zip for extensions.gnome.org
make pot       # regenerate po/stage-manager.pot after changing any UI string (needs gettext)
```

Translations are welcome: start from `po/stage-manager.pot` and drop the
resulting `.po` into a pull request.

## Configuration

Open preferences via:

```bash
gnome-extensions prefs stage-manager-51@hutao75
```

Or click the gear icon in Extension Manager. The **About** page shows the
version, a log viewer and a **Reset All Settings** button.

### Behavior

| Setting | Default | Description |
|---------|---------|-------------|
| Sidebar Layout | Stack | Stack (vertical list) or Arc (full carousel, see below) |
| When a Window Is Maximized | Do nothing | Do nothing, move it to a new workspace, or give it its own stage (Stack layout + Groups mode) |
| Auto-hide Sidebar | Off | Off = shown, stepping aside when a window covers it (macOS default). On = hover to reveal |
| Reserve Space for Sidebar | Off | Maximized windows stop at the sidebar instead of being covered (needs auto-hide off) |
| Card Grouping | Groups | Groups (Stage Manager), Apps (per-app focus), Workspaces, or All Windows |
| Show App Icons | On | Display app icons below thumbnails |
| Show Window Count Badge | On | Show number of windows on group thumbnails |
| Show Current Workspace | On | In workspace mode, also show the current workspace card |
| Show on Empty Desktop | On | Always show the sidebar when every window on the workspace is minimized |
| Hide When a Window Covers It | On | The sidebar slides out while a window sits under it, so that window stays clickable (Stack; no effect with Reserve Space on) |
| Park Stage on Desktop Click | On | Clicking the empty desktop minimizes the current stage into one card (Stack, Groups mode) |

### Shortcuts

None are bound by default. Set them under **Preferences → Behavior → Shortcuts**; they take effect immediately.

| Shortcut | What it does |
|----------|--------------|
| Toggle Sidebar | Reveal or hide the sidebar without moving the mouse to the screen edge |
| Show Desktop | Reveal the wallpaper by parking the current stage (Stack, Groups mode) or minimizing every window |
| Arc: Next Card / Previous Card | Move the Arc carousel to the next or previous card |
| Arc: Activate Card | Activate the front card of the Arc carousel |
| Arc: Close Front Window | Close the front window of the Arc carousel's front card |

### Appearance

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| Sidebar Width | 220px | 120-400 | Thickness of the sidebar: its width on a side edge, its height on the bottom |
| Edge Trigger Width | 4px | 1-20 | Hot zone at screen edge (pixels) |
| Edge Trigger Delay | 250ms | 0-1000 | How long the pointer must rest on the edge before the sidebar opens (0 = instant) |
| Stack Panel Position | Left | | Screen edge the Stack sidebar attaches to: Left, Right, or Bottom (a horizontal strip) |
| Card Base Scale | 70% | 40-100 | Default card size percentage (Stack) |
| Perspective Angle | 22° | 0-45 | 3D Y-axis rotation, 0 = flat (Stack) |
| Animation Duration | 250ms | 0-1000 | Slide animation speed (Stack) |
| Hide Delay | 800ms | 100-5000 | Delay before hiding after the mouse leaves (both layouts) |

### Arc Layout

These live in the **Arc Layout** group of the Appearance page.

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| Panel Position | Left | | Screen edge the Arc carousel attaches to: Left, Right, or Bottom |
| Persistent Mode | Off | | Keep the carousel shown whenever no window overlaps its area |
| Arc Angle Step | 16° | 8-30 | Degrees between adjacent cards |
| Arc Card Scale | 100% | 50-150 | Card size percentage |
| Arc Scroll Speed | 10 | 1-20 | Momentum-scroll speed |
| Hover Fan Delay | 350ms | 0-3000 | How long to hover a group before its windows fan out (0 = never) |
| Hold Expanded Group | On | | Keep a group fanned out briefly after the pointer leaves it |
| Expanded Group Hold Delay | 800ms | 0-5000 | How long it stays fanned out (0 = collapse at once) |
| Hide Active Card | Off | | Hide the card or group holding the focused window |
| Keep Windows Visible | On | | Off = opening a window minimizes the others, so only the newest shows |
| Show in Overview | On | | Show the carousel while the GNOME overview is open |
| Merge Apps Opened From Overview | On | | An app opened from the overview joins the active card's group |

## How It Works

### Groups Mode (default)

1. All visible windows on the current workspace form the **active group**.
2. When you manually minimize a window, it splits into its own **inactive group** in the sidebar. Restoring it later puts it back into whatever stage is active.
3. Click a sidebar card to **swap**: the active group minimizes, the target group unminimizes and comes to the foreground.
4. New windows join the active group **of the workspace they open on**.
5. Click the empty desktop (or use the Show Desktop shortcut) to park the active group as one card.

Stages are **per workspace**, like Stage Manager's own per-Space behaviour: each
workspace keeps its own arrangement, and switching away and back leaves it
intact. A window you drag to another workspace moves to that workspace's stages.
Restoring a window that lives on another workspace takes you there and brings
its whole stage back.

Windows set to **Always on Visible Workspace** (from the title-bar menu), and
windows on a second monitor when workspaces are set to the primary display only,
are left out of stages: swaps never minimize them and they get no card.

### Apps Mode

Windows are grouped by application. Click a sidebar card to focus that app's windows.

### Workspaces Mode

Each workspace is shown as a sidebar card. Click to switch workspaces.

### All Windows Mode

Every open window on every workspace gets its own card, grouped under a workspace
heading, including minimized windows, which are otherwise unreachable without
switching workspaces first. The window you are currently focused on is left out,
since it is already in front of you.

Clicking a card just activates that window; GNOME switches to its workspace for
you. This mode never minimizes, regroups or moves anything, so your stages are
left exactly as they were.

### Arc Layout Mode

Switch **Sidebar Layout** to **Arc** for a completely different sidebar
experience: a stacked-paper carousel, not a repositioned version of the Stack
layout. It has its own grouping (the **Card Grouping** setting only applies to
Stack layout) and its own independent state:

- **One card per window**: every window on the current workspace starts as its
  own card. Grouping is entirely up to you.
- **Click to switch**: clicking a card brings it to the front and shows its
  windows; the others minimize, like swapping stages.
- **Hover to fan**: rest the pointer on a group for the **Hover Fan Delay** and
  its windows fan out into individual cards; move away and they collapse back
  into a stack (after the hold delay, if **Hold Expanded Group** is on).
- **Drag to group, ungroup or reorder**: press and drag a card past a small
  threshold. Drop it **outside** the carousel to merge it into the focused
  window's group, or **inside** to reorder it. Grab a single window's thumbnail
  inside a group to drag just that window onto another card and move it there.
  Right-click a group to split it back into one card per window.
- **Momentum scroll**: the wheel gives the carousel velocity that decays
  naturally, rather than jumping straight to a position.
- **Persistent Mode**: when enabled, the carousel stays shown any time no
  window overlaps its area, instead of only appearing on hover.
- **Keyboard shortcuts**: independent Next/Previous/Activate/Close shortcuts
  for the carousel, in addition to the shared Toggle Sidebar shortcut.

Arc groups and card order last for the whole session, lock screen included,
and start fresh after you log out: GNOME's window numbers are reused between
logins, so remembering them would group unrelated windows. Arc's grouping is a
separate system from Apps mode's card-onto-card merge (the two don't share
state, and switching layouts doesn't affect the other).

## Debugging

Check extension logs:

```bash
journalctl --user -b -g stage-manager
```

Or use the **About** page in the extension preferences, which has a built-in log viewer.

A `record is undefined` error from GNOME's `workspaceAnimation.js` when a
minimized window is restored from another workspace comes from GNOME Shell
itself; it happens with this extension disabled too and is harmless.

## Known Issues

- [ ] Improve Arc Mode for Better Hover & App Selection
- [ ] Merge Both Modes and have core Appearance Section
- [x] Empty System App Appears if no window is Open (the desktop-icons window could get stuck in a stage)

## Uninstall

```bash
make uninstall
```

Or disable/remove via Extension Manager.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
