# Artery desktop

Build with Blood 0.0.22 and its matching store. The Windows build uses the native Blood UI host.

```powershell
blood pkg fetch
blood build desktop.main -o Artery.exe
./Artery.exe
./Artery.exe queue jobs
./Artery.exe sample.torrent payload.bin
```

**Transfers** opens a private queue directory and refreshes it while the view is active. Start the daemon separately to run transfers. Select a row for file priorities, labels, pause or resume, recheck, and remove. **Select transfers** turns row activation into a toggle. **Select matches** selects every matching transfer, including rows beyond the viewport. Pause, resume and recheck apply to that selection. Changing the filter or search clears it. Removal takes an explicit confirmation and keeps the payload on disk.

Click a column heading to sort and click again to reverse the order. The name column is always visible. The transfer and file lists mount only the rows intersecting the viewport. Use the wheel or scrollbar to browse. With a row focused, use Up and Down, Page Up and Page Down, or Home and End. Enter or Space activates a transfer row or changes the priority of a focused file. Padding files have no priority control.

Open **Files** and select **Peers and pieces** for current download inventories and availability across up to 16 ranges. While seeding, this tab shows the incoming TCP connections, their IP addresses where available, protocol versions, connection ages, sent bytes and rates. **Seeding** in Transfers selects completed jobs with recent incoming connections. They remain visible under **Complete**. The graph uses the sharing daemon’s session counter when available so that closing a socket cannot add the same data twice. The tab keeps pending priority edits. Configured endpoints are shown separately. Changing views or closing the desktop leaves the daemon running.

Select **Trackers** in the transfer details to see the torrent’s saved tracker tiers. The standalone **Inspector** also shows tiers from the selected torrent file, including the private flag. Tracker addresses show the scheme, host and explicit port. Announce activity is unavailable in these views. [Tracker inspection](protocol/inspection.md)

Open **Activity** after opening a queue. The newest events appear first, and up to 128 events are kept in the view. Select an event for its timestamp, transfer ID, revision and verified bytes. Use the wheel or scrollbar, or focus an event and use the arrow keys, Page Up, Page Down, Home and End. Activity refreshes while open. Use **Refresh history** to retry a failed read. The view keeps its last readable entries during an error and reports when the queue replaces or drops history.

**Preferences** saves the theme, row density, visible columns, sort order and bandwidth graph setting for the current user. Changes apply immediately across queues. **Restore defaults** returns to dark mode, comfortable rows, name order and the default columns. Short windows give the transfer list priority over the graph. The queue bandwidth limit stays with the queue and applies on the next start or resume. **Show transfer completion notices** reports new completions in the Transfers status line and sends an accessibility announcement where supported.

Preferences live in `Artery/desktop-preferences` under `%LOCALAPPDATA%` on Windows, `~/Library/Application Support` on macOS, and `$XDG_CONFIG_HOME` or `~/.config` on Linux. The file contains display choices and the notification toggle. Queue paths, torrent paths, peer addresses, transfer labels, search text and credentials are never saved in it. A missing file uses defaults. An unreadable file also uses defaults and reports the issue in Preferences. Saving replaces the file atomically, with the last save taking precedence when multiple windows use the same profile.

Enter or paste paths into the queue and inspector fields. The pinned Blood compiler rejects the optional Windows dialog package at link time, and the Linux picker host reports it as unsupported. macOS dialogs and OS notifications are outside the current desktop build. Native window chrome follows the selected theme when the host supports it. Blood 0.0.22 has no public system appearance or tray API.

| Shortcut on Windows | Action |
| --- | --- |
| Ctrl+1 / Ctrl+2 / Ctrl+3 / Ctrl+, | Transfers / Inspector / Activity / Preferences |
| Ctrl+F | Focus transfer search |
| Ctrl+R | Refresh the queue or activity history |
| Ctrl+A with a transfer row focused | Select all matching transfers |
| Escape in Preferences, Activity or transfer details | Return to the previous view |

On macOS, use Command in place of Ctrl.

**Inspector** reads local metadata and can verify a local regular data file. Queue I/O, inspector verification and preference saves run in a scoped Blood task. Switching paths or leaving the inspector discards obsolete results. Inspector cancellation is checked between pieces, and queue cancellation is checked after the directory scan and between records. An in-progress filesystem call may still finish. A command already written to the queue can still take effect.

## Native frame verification

Build `blood build frames.main --dev -o frames.exe` separately from the application. Run `./frames.exe` for an isolated temporary queue, or run `./frames.exe QUEUE ID` against a synthetic queue with that ID in the initial viewport. Pass a new, empty directory as a third argument to retain the three queue BMP frames. These capture file names, paths and peer information. Keep captures private.

The checker uses Blood's native offscreen window, host text and GPU readback. It checks pixel variation, activates the peer and tracker tabs, and compares the resulting frames. It opens Activity with the keyboard, checks its loaded frame and exercises refresh and keyboard jumps using an isolated journal. It exercises Tab, Enter and Escape in Preferences, clicks the bandwidth graph toggle, reloads preferences from an isolated file and checks that a file priority control fits at 760 × 580. It exits nonzero if the graphics host is unavailable. An earlier run on Windows 11 during an authenticated daemon transfer showed one peer advertising all 17 pieces. The 4,194,317-byte payload matched its source after completion.

## Verification

The Windows 11 x64 desktop and frame checker build with Blood 0.0.22. The isolated frame run exercised the Preferences focus order, theme change, mouse toggle, preference reload and file layout at 760 × 580. Desktop tests also covered failed saves, malformed files, cross-queue sort order and pending file edits.

Windows 11 x64 with Blood 0.0.22. Windows UI Automation and keyboard input exercised a 32-transfer local queue made by the CLI. The window mounted seven transfer rows at its default size. Sorting, selection, compact rows, the Category column, the light theme and Home/End worked. The CLI confirmed the download limit saved in Preferences. A 36-file torrent also passed a keyboard jump to the last file and a saved priority change, which the CLI read back.

Independent Windows CLI processes transferred a 700,013-byte fixture over IPv4 loopback. The SHA-256 of the received bytes matched the source, and a separate native desktop process verified that image against the torrent. Blood scene tests route a wheel event through the rendered list and verify that keyboard focus follows rows mounted after a jump.

macOS and Linux native hosts, trackpad momentum and screen-reader narration remain unverified. A window close joins its worker and may wait for an outstanding filesystem call.
