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

With a queue open, choose **Add transfer**. Select **Torrent file** and enter the path, or select **Magnet link** and paste the URI. Choose how to find peers.

- **Explicit peers** accepts up to eight unique numeric IP:port peers separated by commas. Torrent files also accept bare ports for IPv4 loopback.
- **Local network** listens on one trusted interface for announcements about the selected public torrent file. Enter an IPv4 address or an IPv6 address with its numeric scope. [Local discovery](protocol/discovery.md#local-queue-jobs) waits without holding a transfer slot. The Downloading view lists waiting jobs as **Finding peers**.
- **Peer exchange** starts each public TCP attempt with up to eight trusted peers, either all loopback or all public. Peers may share connected addresses and suggest other ports. [Address and connection limits](protocol/discovery.md#queued-peer-exchange)
- **DHT once** resolves a magnet now and saves the returned peers. Payload downloads can proceed after the node goes offline.
- **DHT on each attempt** saves a trusted loopback node and [looks up payload peers again](protocol/dht.md#persistent-queue-jobs) on retries and after interrupted downloads. A torrent file can be queued offline. Magnet admission requires a TCP peer for metadata.
- **Tracker list** is available for a public torrent file. Enter the path to your own text file containing one to eight exact URLs, one per line. Choose **Review trackers** to see the torrent ID, size and approved tracker origins in tier order. Choose **Approve and add** to save the job. **Edit list** or Escape returns to the form without saving. The submit shortcut cannot confirm a review.

For DHT, enter `127.0.0.1:port` or `[::1]:port`. Use brackets for IPv6 and ports 1024–65535. The queue IP filter applies to magnet peers, peer exchange and DHT contacts. The URI supplies only the info hashes. Tracker URLs, web seeds and embedded peers grant no network access.

A tracker review makes no network requests. Check the complete URLs in your trusted file. The review hides paths and queries, which may contain credentials. If either the torrent or selected URLs change, repeat the review. The [tracker rules](protocol/queue-trackers.md) apply when the daemon runs.

Use public torrent identifiers. The metadata request discloses the info hash before Artery can learn whether the torrent is private. Verified private metadata stops resolution. The worker has a 30-second network budget and checks for cancellation during socket waits. **Cancel** is available until the queue write begins. The daemon receives the resolved metainfo and selected peer source through the regular queue.

Choose **Create torrent** in Transfers or Inspector. Enter a local file or folder and a new output path, then select **v1**, **v2** or **Hybrid**. Creation reads files in place. Directory torrents retain their relative paths and use the source folder name. Use a stable local source tree with regular files. Artery refuses symbolic links within the tree and omits empty directories. **Verify source after hashing** reads the pieces again before publishing. The form shows hashing, verification and publishing status. Publication requires hard-link support in the destination directory and fails if the output already exists. Select **Inspect torrent** to open the resulting metainfo.

Click a column heading to sort and click again to reverse the order. The name column is always visible. The transfer and file lists mount only the rows intersecting the viewport. Use the wheel or scrollbar to browse. With a row focused, use Up and Down, Page Up and Page Down, or Home and End. Enter or Space activates a transfer row or changes the priority of a focused file. Padding files have no priority control.

Open **Files** and select **Peers and pieces** for current download inventories and availability across up to 16 ranges. While seeding, this tab shows the incoming TCP and uTP connections, their IP addresses where available, protocol versions, connection ages, sent bytes and rates. **Seeding** in Transfers selects completed jobs with recent incoming connections. They remain visible under **Complete**. The graph uses the sharing daemon’s session counter when available so that closing a socket cannot add the same data twice. The tab keeps pending priority edits. Configured endpoints are shown separately. Changing views or closing the desktop leaves the daemon running.

Select **Trackers** in the transfer details to see the torrent’s saved tracker tiers. The standalone **Inspector** also shows tiers from the selected torrent file, including the private flag. Tracker addresses show the scheme, host and explicit port. For jobs with approved trackers, this tab also shows the last recorded announce counts, failures, returned and allowed peers and interval. Older revisions are labelled. These are aggregate counters. The inspector only reads metadata. [Tracker inspection](protocol/inspection.md)

Open **Options** for per-torrent download and upload caps. Enter bytes per second, using 0 for unlimited or 32768 through 1099511627776. **Save limits** writes edited directions only. External changes to untouched fields survive. **Discard edits** restores the latest saved values. A shared limit or speed schedule may impose a lower rate.

Choose **Rarest first** or **Sequential** to change the order for the next start or resume. Switching download transport wakes the worker. **uTP** works with direct peers and queued DHT discovery. Tracker, proxy, local discovery and peer exchange jobs display **TCP only**. Leaving details discards pending limit edits. The details view closes if a refresh confirms that the job has left the public queue.

Open **Activity** after opening a queue. The newest events appear first, and up to 128 events are kept in the view. Select an event for its timestamp, transfer ID, revision and verified bytes. Use the wheel or scrollbar, or focus an event and use the arrow keys, Page Up, Page Down, Home and End. Activity refreshes while open. Use **Refresh history** to retry a failed read. The view keeps its last readable entries during an error and reports when the queue replaces or drops history.

**Preferences** saves the theme, row density, visible columns, sort order and bandwidth graph setting for the current user. Changes apply immediately across queues. **Restore defaults** returns to dark mode, comfortable rows, name order and the default columns. Short windows give the transfer list priority over the graph. The queue bandwidth limit stays with the queue and applies on the next start or resume. **Show transfer completion notices** reports new completions in the Transfers status line and sends an accessibility announcement where supported.

Preferences live in `Artery/desktop-preferences` under `%LOCALAPPDATA%` on Windows, `~/Library/Application Support` on macOS, and `$XDG_CONFIG_HOME` or `~/.config` on Linux. The file contains display choices and notice preferences. On Windows x64, an [optional tray icon and silent completion notices](compatibility/tray.md) use separate settings, both disabled by default. Queue paths, torrent paths, peer addresses, transfer labels, search text and credentials are never saved in it. A missing file uses defaults. An unreadable file also uses defaults and reports the issue in Preferences. Saving replaces the file atomically, with the last save taking precedence when multiple windows use the same profile.

On Windows x64, **Browse…** selects a single torrent in **Add transfer** or **Inspector**. [Windows appearance and picker support](compatibility/native-windows.md) explains the system theme and dialog limits. Enter paths manually on other platforms. Native window chrome follows the selected theme when the host supports it.

| Shortcut on Windows | Action |
| --- | --- |
| Ctrl+1 / Ctrl+2 / Ctrl+3 / Ctrl+, | Transfers / Inspector / Activity / Preferences |
| Ctrl+F | Focus transfer search |
| Ctrl+O / Ctrl+N | Add a transfer to the open queue / Create a torrent |
| Ctrl+Enter | Submit the add-transfer or creation form |
| Ctrl+R | Refresh the queue or activity history |
| Ctrl+A with a transfer row focused | Select all matching transfers |
| Escape in Preferences, Activity or transfer details | Return to the previous view |
| Escape during transfer removal confirmation | Dismiss the prompt and return focus to Remove |
| Escape in an add-transfer or creation form | Cancel pending work or return to the previous view |

On macOS, use Command in place of Ctrl.

Activating **Remove** focuses **Cancel**. Press Tab to reach **Remove transfer**, then Enter or Space to submit the removal. Focus moves to transfer search after submission.

**Inspector** reads local metadata and can verify a local regular data file. Queue I/O, inspector verification and preference saves run in a scoped Blood task. Switching paths or leaving the inspector discards obsolete results. Inspector cancellation is checked between pieces, and queue cancellation is checked after the directory scan and between records. An in-progress filesystem call may still finish. A command already written to the queue can still take effect.

## Native frame verification

Build `blood build frames.main --dev -o frames.exe` separately from the application. Run `./frames.exe` for an isolated temporary queue, or run `./frames.exe QUEUE ID` against a synthetic queue with that ID in the initial viewport. Pass a new, empty directory as a third argument to retain the four queue BMP frames. These capture file names, paths and peer information. Keep captures private.

The checker uses Blood's native offscreen window, host text and GPU readback. It checks pixel variation, activates the peer, tracker and options tabs, edits and discards a download limit, verifies Tab order and compares the resulting frames. It opens Activity with the keyboard, checks its loaded frame and exercises refresh and keyboard jumps using an isolated journal. It exercises Tab, Enter and Escape in Preferences, clicks the bandwidth graph toggle, reloads preferences from an isolated file and checks that a file priority control fits at 760 × 580. It exits nonzero if the graphics host is unavailable. An earlier run on Windows 11 during an authenticated daemon transfer showed one peer advertising all 17 pieces. The 4,194,317-byte payload matched its source after completion.

The isolated run also opens the add-transfer and creation forms at 760 × 580. It adds torrent files with local discovery, peer exchange and persistent DHT discovery, enters a magnet and bootstrap, checks cancellation and return focus, creates a verified v2 torrent, and opens it in Inspector. To exercise an independent loopback fixture, run `./frames.exe --magnet QUEUE URI PEER` for explicit peers, `./frames.exe --pex-magnet QUEUE URI PEER` for peer exchange, `./frames.exe --dht-magnet QUEUE URI BOOTSTRAP` for a snapshot or `./frames.exe --lookup-magnet QUEUE URI BOOTSTRAP` for repeated discovery with an isolated queue. Each command submits the magnet through the offscreen controls and writes the resulting transfer to that queue.

At 760 × 580 the checker also opens the removal prompt with Enter, checks that Tab reaches the fully visible confirmation button, and verifies that Escape restores focus without submitting a command.

For a complete desktop-to-runner restart test, pass the absolute frame checker path to `interop routed-magnet BT NEW_DIRECTORY 4|6 FRAMES`. Use a fresh directory for each address family. Windows 11 x64 and Ubuntu x64 under WSL2 (Xvfb with software Vulkan) both admitted a hybrid magnet through the native form, stopped during a silent lookup, and [recovered data from a different seed](protocol/dht.md#persistent-queue-jobs). Each copy matched all 870,015 bytes.

## Verification

The Windows 11 x64 desktop and frame checker build with Blood 0.0.22. The isolated frame run exercised the Preferences focus order, theme change, mouse toggle, preference reload and file layout at 760 × 580. Desktop tests also covered failed saves, malformed files, cross-queue sort order and pending file edits.

Windows 11 x64 with Blood 0.0.22. Windows UI Automation and keyboard input exercised a 32-transfer local queue made by the CLI. The window mounted seven transfer rows at its default size. Sorting, selection, compact rows, the Category column, the light theme and Home/End worked. The CLI confirmed the download limit saved in Preferences. A 36-file torrent also passed a keyboard jump to the last file and a saved priority change, which the CLI read back.

Independent Windows CLI processes transferred a 700,013-byte fixture over IPv4 loopback. The SHA-256 of the received bytes matched the source, and a separate native desktop process verified that image against the torrent. Blood scene tests route a wheel event through the rendered list and verify that keyboard focus follows rows mounted after a jump.

`interop queue-pex BT DAEMON NEW_DIRECTORY FRAMES` also exercises the magnet form against an independent TCP seed. Windows 11 x64 and Linux X11 under Xvfb both saved only the explicit bootstrap and matched the source metadata for a hybrid magnet.

On Windows 11 x64 build 26300 with Blood 0.0.22, the offscreen add form resolved a v1 magnet through a direct peer and a hybrid magnet through a separate Artery DHT fixture. The seeder and queue runner were separate Artery CLI processes from the same checkout. Both loopback transfers matched all 700,013 source bytes and passed recheck using the queued metainfo. Desktop tests created and verified v1, v2 and hybrid torrents from both file and directory sources, preserved existing output, and cancelled a stalled metadata handshake before it could try the next peer.

Linux X11 was exercised under [Xvfb with software Vulkan](compatibility/linux-ui.md). Native Wayland, macOS, trackpad momentum and screen-reader narration remain unverified. Closing the window joins its worker and may wait for a filesystem call.
