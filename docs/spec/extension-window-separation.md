# Windows opened as tabs

Magnetite's pages live in one window's sidebar. A window Chromium opens by
itself — for an extension, or for a page, or as a page's pop-up — breaks
that: it is a plain Chrome window the sidebar does not know, so an extension
working through `chrome.tabs` sees no tab in it, a debugger cannot attach
to it, and on Windows, where such a window cannot be hidden, every retry of
the extension leaves another window standing. This spec is about keeping
those windows inside Magnetite as tabs.

## The setting

Settings → General → Windows has **Open automatically created windows as tabs**
(`settings.windows_as_tabs`, on unless turned off; this device's own
choice, never synced, applied at once without a restart). The Japanese
wording of the label is 「自動で開くウィンドウを本体のタブで開く」. On,
the behaviour below holds. Off, everything is as it was before the setting
existed: an extension's tab is taken only from a page of ours, a page's
pop-up opens as a window of its own, and a stray window on Windows stays
visible until its first load closes it.

## Extension tabs, whoever asks

A tab an extension opens (`chrome.tabs.create`, or a tab of a window from
`chrome.windows.create`) is asked about in `on_before_popup`
(`EXTENSION_TAB_POPUP`, `extension-tab.patch` in Magnetite's CEF). It
becomes a tab of ours, with its Chromium identity kept — the id
`chrome.tabs.get`, `update` and `remove` use, and the target a debugger
attaches to — in these cases:

- The request comes from a page of ours (or a system page's shadow): as
  before, the tab goes beside that page, at the index and pinning asked
  for.
- The request comes from no page of ours — an extension's background
  (service worker) asking on its own. With the setting on, the profile is
  read from the requesting browser's request context, and the tab goes
  beside that profile's page that had the keyboard last in the current
  window (else the profile's most recently made page). A profile Magnetite
  did not make, or a profile with no page open, takes nothing: the request
  is left to Chromium, whose window goes the stray way below.

An implicit new-tab page still opens nothing unless the profile's new
tabs open an extension's page (`settings.new_tab_opens`). With the global
setting on, an explicitly requested `about:blank` is taken as a real tab
from creation: callers may navigate or attach to the same Chromium tab ID
later. This applies uniformly to all extensions; no extension-specific
preferences or allowlists. When the view callback is reached for a
context-based request, the recorded same-profile owner is used only after
the requesting browser and its request context are revalidated.

## A page's pop-up windows

A pop-up a page opens for itself (`window.open` with window features,
`NEW_POPUP`) — a sign-in window ("Sign in with Google") is the common one —
becomes a tab of this window with the setting on: it is taken as the page's
own tab (`expect_page_tab`), beside the page that opened it. The tab is the
very browser Chromium made for the pop-up, so the pop-up keeps its way back
to its opener, as it does in a window of its own. With the setting off, the
pop-up opens as a real window, as in other browsers.

The tab route is the one a page's foreground tab already takes, and it
declines where it declines there: a page locked to its site that is not
signing in (its links open as a peek instead), a mini window's page, and a
pop-up with no address to show. Those pop-ups open as windows, as before —
by those features' own rules, not this setting's.

## Stray windows

A browser Chromium made in a window of its own (a *stray*) is hidden at
once and, at its first load, closed, its address opened as a tab of the
profile its request context belongs to (`stray.rs`). Hiding is now on
Windows too (the top-level window above the browser's window,
`win::show_window_of`), with the setting on; macOS already hid it. A stray
whose context Magnetite does not know is closed without opening anything,
as before.

## What stays a window

Each of these was checked against "every window becomes a tab"; each stays
a window for the reason given:

- **An extension's pop-up window** (`chrome.windows.create({type:
  "popup"})`, e.g. Bitwarden's passkey window): the extension keeps
  watching the window, and ending it ends what it is for — it falls back
  to the browser's own dialog or fails. Where a platform can tell such a
  window apart (macOS), it is kept and focused, as before.
- **DevTools windows** Chromium opens itself (Inspect on an extension
  popup): they have no address to open as a tab. They are shown, never
  hidden.
- **Picture-in-picture** (`documentPictureInPicture`): Chromium's own
  floating window, filled by its opener; it has no address to open
  elsewhere, and refusing it leaves the page with none.
- **An extension's action popup**: transient UI anchored to the toolbar
  button; it is not created as a window through any of these paths.

## Limits

- Tab identity for a background-issued tab is kept when the popup's view
  reaches a Magnetite view delegate, which is how Magnetite's CEF hands
  tabs over. If a build's CEF creates such a tab without asking
  `on_before_popup` or without that hand-over, only the stray route
  applies: the address still opens as a tab of ours and no window is left
  standing on Windows, but the tab is a new one, not the tab the extension
  asked for. Keeping the identity in that case is work for
  magnetite-cef, not for this repository.
- On Linux, CEF does not say which kind of window Chromium made: a stray
  showing an extension's own page keeps its window, as before
  (`stray.rs`).

## Data

- `settings.windows_as_tabs` in `<data-dir>/state.json`: a bool, `true`
  when never set. Not synced.

## Not built yet

- Telling a pop-up window apart from a normal stray on Windows (macOS
  tells by the missing tab strip), so that a pop-up window there is kept
  and focused instead of going the stray way.
