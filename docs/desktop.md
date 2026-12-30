# Artery desktop

Build with Blood 0.0.22 and its matching store. The Windows build uses the native Blood UI host.

```powershell
blood pkg fetch
blood build desktop.main -o Artery.exe
./Artery.exe
./Artery.exe queue jobs
./Artery.exe sample.torrent payload.bin
```

**Transfers** opens a private queue directory and refreshes it while the view is active. Start the daemon separately to run transfers. Select a row for file priorities, labels, pause or resume, recheck, and remove. **Select transfers** turns row activation into a toggle. **Select matches** selects every matching transfer, including rows beyond the viewport. Pause, resume and recheck apply to that selection. Use **To top**, **Up**, **Down** or **To bottom** to move selected public downloads together in queue order. To update labels, choose **Edit labels**, then set the category or add, remove or replace tags. Choose **Apply labels** to save the edit for all selected transfers. Changing the filter or search clears the selection. Removal takes an explicit confirmation and keeps the payload on disk.

Open **Subscriptions** in the queue to review feed rules and receipt counts. Choose **New subscription** to enter a name, the exact RSS or Atom feed URL, comma-separated numeric peers and space-separated torrent URLs. Select **Review approvals** to check every address before **Approve and save**. Polling starts enabled and matched transfers start paused. You can pause or resume polling and choose whether future transfers start paused. These settings leave existing transfers alone.

Use **Matching rules** to edit title filters, episode ranges and size limits in bytes. A blank field clears that rule. **Save rules** keeps receipts and approved sources. If the subscription changed elsewhere, copy your edits before closing the draft and reopening the current rules.

Choose **Job defaults** to set piece order, first and last piece priority, and upload and download limits for future matches. Enter rates in bytes per second or use 0 for unlimited. **Reset fields to standard defaults** changes the draft. Choose **Save job defaults** to apply it. If another editor saved changes, compare the current settings with your draft before confirming.

Use **All categories** and **All tags** to choose labels assigned in the open queue. Type in the picker to narrow its choices, then press Tab to reach the matching labels. A named choice matches the full label, including capitalization. Hidden formatting characters appear as decimal Unicode escapes in the picker and active filter button. **Unassigned** shows transfers without a category and **Untagged** shows transfers without any tags. Category, tag, state and search filters apply together. Transfer search still matches partial names, hashes, categories and tags. Press Escape or choose **Back to transfers** to leave a picker without changing its filter. Choose **All categories** or **All tags** again to clear that filter. Refresh keeps the chosen filters and drops selections that no longer match.

You can search the picker using either the original label or the escape text it shows. Shortened choices preserve the beginning and end. Open a long choice to read its full label, then choose **Apply exact filter**. Use **View current label** in the picker to read a shortened active filter.

With a queue open, choose **Add transfer**. Select **Torrent file** and enter the path, or select **Magnet link** and paste the URI. Choose how to find peers.

- **Explicit peers** accepts up to eight unique numeric IP:port peers separated by commas. Torrent files also accept bare ports for IPv4 loopback.
- **Local network** listens on one trusted interface for announcements about the selected public torrent file. Enter an IPv4 address or an IPv6 address with its numeric scope. [Local discovery](protocol/discovery.md#local-queue-jobs) waits without holding a transfer slot. The Downloading view lists waiting jobs as **Finding peers**.
- **Peer exchange** starts each public TCP attempt with up to eight trusted peers, either all loopback or all public. Peers may share connected addresses and suggest other ports. [Address and connection limits](protocol/discovery.md#queued-peer-exchange)
- **DHT once** resolves a magnet now and saves the returned peers. Payload downloads can proceed after the node goes offline.
- **DHT on each attempt** saves a trusted loopback node and [looks up payload peers again](protocol/dht.md#persistent-queue-jobs) on retries and after interrupted downloads. A torrent file can be queued offline. Magnet admission requires a TCP peer for metadata.
- **Tracker list** is available for a public torrent file. Enter the path to your own text file containing one to eight exact URLs, one per line. Choose **Review trackers** to see the torrent ID, size and approved tracker origins in tier order. Choose **Approve and add** to save the job. **Edit list** or Escape returns to the form without saving. The submit shortcut cannot confirm a review.

For DHT, enter `127.0.0.1:port` or `[::1]:port`. Use brackets for IPv6 and ports 1024–65535. The queue IP filter applies to magnet peers, peer exchange and DHT contacts. The URI supplies only the info hashes. Tracker URLs, web seeds and embedded peers grant no network access.

Choose **Initial options** or Tab to it and press Enter to set a category, comma-separated tags, and separate download and upload limits for a new public transfer using **Explicit peers**. Leave a limit blank or enter `0` for no per-transfer cap. Nonzero limits must be whole numbers from 32,768 to 2,147,483,646 bytes per second. Labels and limits are saved with the new job and can be combined with **Add paused**.

**Back to source** or Escape returns to the source fields and keeps the draft. Switching peer modes also keeps the draft. Choose **Explicit peers** again or clear the initial fields to continue with a different peer mode. To reopen a removed job, clear the initial fields and turn off **Add paused**. Leaving the Add transfer form clears the draft.

With **Explicit peers** or **DHT once**, turn on **Add paused** to queue a new transfer that waits for **Resume**. Tab to the toggle and press Space to change it. Artery still contacts peers to resolve magnet metadata before adding the job. **DHT once** also queries the loopback node. If you switch to another peer mode, return to a supported mode and clear **Add paused** before submitting with that mode. Leaving the form resets the toggle. To reopen a removed job, use the regular add flow.

A tracker review makes no network requests. Check the complete URLs in your trusted file. The review hides paths and queries, which may contain credentials. If either the torrent or selected URLs change, repeat the review. The [tracker rules](protocol/queue-trackers.md) apply when the daemon runs.

Use public torrent identifiers. The metadata request discloses the info hash before Artery can learn whether the torrent is private. Verified private metadata stops resolution. The worker has a 30-second network budget and checks for cancellation during socket waits. **Cancel** is available until the queue write begins. The daemon receives the resolved metainfo and selected peer source through the regular queue.

Choose **Create torrent** in Transfers or Inspector. Enter a local file or folder and a new output path, then select **v1**, **v2** or **Hybrid**. Creation reads files in place. Directory torrents retain their relative paths and use the source folder name. Use a stable local source tree with regular files. Artery refuses symbolic links within the tree and omits empty directories. **Verify source after hashing** reads the pieces again before publishing. The form shows hashing, verification and publishing status. Publication requires hard-link support in the destination directory and fails if the output already exists. Select **Inspect torrent** to open the resulting metainfo.

Click a column heading to sort and click again to reverse the order. The name column is always visible. The transfer and file lists mount only the rows intersecting the viewport. Use the wheel or scrollbar to browse. With a row focused, use Up and Down, Page Up and Page Down, or Home and End. Enter or Space activates a transfer row or changes the priority of a focused file. Padding files have no priority control.

Opening transfer details moves focus to **Back to transfers**. Tab to **Files** and press Down to reach the first editable priority. Escape or **Back to transfers** returns focus to the transfer row, or to transfer search if the row is gone. File priority buttons expose their current priority and file path to accessibility tools.

If a refresh removes the open transfer, keyboard focus moves from its details to transfer search. Page Up and Page Down reach the nearest remaining editable file at either end when a page jump lands in padding.

Choose **Actions** beside a transfer name, or press Shift+F10 with that row focused. The panel names the transfer and offers **Details**, **Pause** or **Resume** as applicable, **Recheck**, and **Remove**. These actions apply to that transfer alone, including while several transfers are selected. The panel follows the same transfer through sorting and refresh. **Close** or Escape returns focus to its Actions button if the row still matches the filter. Save or cancel any open label edits before opening Actions. On Windows, use the button or shortcut to open the panel.

To change direct sources on an unfinished public TCP or uTP download, open **Files → Peers and pieces → Edit configured peers**. Enter the entire new list, then choose **Review peer list**. Check the name, ID and every endpoint before **Confirm replacement**. If the job or name changed, reopen the editor. A paused job stays paused.

Open **Files** and select **Peers and pieces** for current download inventories and availability across up to 16 ranges. While seeding, this tab shows the incoming TCP and uTP connections, their IP addresses where available, protocol versions, connection ages, sent bytes and rates. **Seeding** in Transfers selects completed jobs with recent incoming connections. They remain visible under **Complete**. The graph uses the sharing daemon’s session counter when available so that closing a socket cannot add the same data twice. The tab keeps pending priority edits. Configured endpoints are shown separately. Changing views or closing the desktop leaves the daemon running.

With [adaptive public seeding](protocol/adaptive-diagnostics.md) enabled,
**Peers and pieces** also shows the selected job's incoming candidates,
interested peers, granted permits and optimistic permit count. An interested
peer can be waiting for a turn. The panel disappears when the sample is more
than 3.5 seconds old, even if a background refresh is still running.

Open **Pieces** in transfer details to inspect individual pieces in torrent order. **Previous pieces** and **Next pieces** show six rows at a time. With either button focused, use Left, Right, Page Up or Page Down to change pages, and Home or End to jump to either end. Each row reports verification or download state and the number of participating peers that advertise that piece when their inventories are known. Zero peers is an observation. Missing or expired observations appear as unknown. Verified states outside an active download come from the engine’s current verification record.

To replace approved endpoints for a public tracker job, pause it and wait
for **Paused**. Open **Trackers → Replace approved trackers**. Enter the
path to a trusted local list of one to eight exact URLs, one per line.
Check the full URLs in the file, including paths and queries hidden from
the review. Confirm the transfer ID and proposed origins. Saving leaves
the job paused. Resume when you want to use the new list.

Select **Trackers** in the transfer details to see the torrent’s saved tracker tiers. The standalone **Inspector** also shows tiers from the selected torrent file, including the private flag. Tracker addresses show the scheme, host and explicit port. For jobs with approved trackers, this tab also shows the last recorded announce counts, failures, returned and allowed peers and interval. Older revisions are labelled. These are aggregate counters. The inspector only reads metadata. [Tracker inspection](protocol/inspection.md)

To rename a public transfer, open **Transfer Details → Options**, edit
**Display name**, press Tab to reach **Save display name** and press
Enter. A successful save refreshes the row. If another command changes the
transfer or another edit saves its name while you have a draft, refresh the
details and check the current name before saving again.
The [display name](adr/0105-public-display-names.md) leaves the original
files and their locations intact.

Open **Options** for per-torrent download and upload caps. Enter bytes per second, using 0 for unlimited or 32768 through 1099511627776. **Save limits** writes edited directions only. External changes to untouched fields survive. **Discard edits** restores the latest saved values. A shared limit or speed schedule may impose a lower rate.

For a public transfer, choose **Options** → **Edit share limits**.
Enter `inherit` for the daemon ratio or a [ratio](protocol/bandwidth.md#public-job-share-limits)
from `0` to `1000` with up to three decimal places. Zero stops sharing.
A lower daemon ratio still applies.

For seeding time and inactivity, enter `inherit` for the queue default,
`off` to disable that timer, or `0` through `525600` whole minutes.
Zero satisfies the timer immediately. The default mode and **Any enabled timer**
stop when either enabled timer expires. **All enabled timers** waits for
every enabled timer. Use an inherited ratio with that mode when a timer is active.

**Save share limits** checks the job and its saved policy again. If another
writer changed them, the editor keeps your changes and refreshes untouched
fields. Check the new saved values and choose **Save reviewed limits** to
retry. If the queue could not be read, refresh before retrying.
**Back to job options** discards an unsaved edit and returns focus to
**Edit share limits**.

Choose **Rarest first** or **Sequential** to change the order for the next start or resume. Switching download transport wakes the worker. **uTP** works with direct peers and queued DHT discovery. Tracker, proxy, local discovery and peer exchange jobs display **TCP only**. Leaving details discards pending limit edits. The details view closes if a refresh confirms that the job has left the public queue.

In **Options**, use **Toggle first and last piece priority** to prioritize the edges of selected files. Tab to the button and press Enter or Space. The saved setting applies on the next start or resume and works with either piece order.

Open **Activity** after opening a queue. The newest events appear first, and up to 128 events are kept in the view. Select an event for its timestamp, transfer ID, revision and verified bytes. Use the wheel or scrollbar, or focus an event and use the arrow keys, Page Up, Page Down, Home and End. Activity refreshes while open. Use **Refresh history** to retry a failed read. The view keeps its last readable entries during an error and reports when the queue replaces or drops history.

**Preferences** saves the theme, row density, visible columns, sort order and bandwidth graph setting for the current user. Changes apply immediately across queues. **Restore defaults** returns to dark mode, comfortable rows, name order and the default columns. Short windows give the transfer list priority over the graph. **Show transfer completion notices** reports new completions in the Transfers status line and sends an accessibility announcement where supported.

**Queue bandwidth** has separate save actions for the download limit and the upload ceiling. Both use whole bytes per second. Enter 0 or a value from 32,768 through 1,099,511,627,776 without separators. The download limit applies on the next start or resume. The upload ceiling can take effect while the queue daemon is sharing. The daemon rechecks it on upload demand, with checks spaced at least 500 ms apart. A write already authorized may finish. Zero clears the extra ceiling. Stricter daemon, scheduled and per-transfer limits still apply. Preferences shows the saved settings and reports read or save failures. If the queue becomes unavailable, Preferences keeps your edits and retries the read before allowing a save. Both settings stay with the queue.

Choose **Save both limits** to publish the download limit and the upload ceiling together. The first paired save migrates the queue to one record. Use only current Artery clients and daemons afterward. The individual save buttons still work and preserve the other saved limit. If a refresh fails, wait for the queue to become available. If saved values change or become unreadable, review the latest settings and enter both values again before saving them together. You can repair a corrupt regular record this way. A damaged pair blocks new payload grants until repaired. If a paired write reports an error, check the refreshed values before retrying because the write may already be visible. See [paired queue rates](protocol/bandwidth.md#saving-both-normal-rates).

Activate **Queue bandwidth** in the Preferences header to focus the download limit. Tab through the limit fields and save buttons to **Alternate speed schedule**. Enter `daily` or comma-separated start days such as `mon,wed,fri`. Enter start and end times as `HH:MM` in UTC. The start is inclusive and the end is exclusive. An earlier end time continues into the next day. Equal times are invalid. For each rate, enter 0 for unlimited or 32768 through 1099511627776 bytes per second.

Use Tab to move through the fields and Enter on **Save schedule** or **Disable schedule**. Escape returns focus to **Alternate speed schedule**. Press Escape again to return to **Queue bandwidth** in the Preferences header. Artery keeps drafts during read failures. If the initial read fails, the rate fields start blank. If the saved schedule changes while you edit, use **Discard edits** to load the saved values before trying again. Restart the sharing daemon to load saved schedule changes. The queue upload ceiling and per-transfer caps still apply. See [queue bandwidth](protocol/bandwidth.md) for when downloads load the schedule.

**Queue bandwidth** shows the effective saved mode. With a valid saved schedule, Tab from **Alternate speed schedule** to **Switch speed mode** and press Enter or Space. The manual selection lasts until the next UTC transition. Saving or disabling the schedule clears it. Pending bandwidth and schedule edits stay available after a switch.

Open **Queue seeding timers** in Preferences to edit the queue-wide seeding and inactivity defaults. Tab between the two fields and activate **Save both timers** to save them together. Use `-1` to turn a timer off, or enter whole minutes from 0 through 525600. Zero takes effect immediately when the timer applies. Public jobs use the queue defaults for each timer that inherits through both the job and its matching categories. Explicit job and category values take precedence. See [seeding and inactivity timers](protocol/bandwidth.md#seeding-and-inactivity-timers).

Escape returns focus to **Queue seeding timers**. Drafts stay with the open queue as you navigate. If saved timer settings change or become unavailable, use **Reload saved values** and review them alongside your retained draft before saving again. Use **Discard edits** to restore the fields to the saved values. Finish or discard edits before changing queues.

If another client changed the rule or the active mode, the desktop refreshes the saved state and leaves the newer choice in place. Check the displayed mode before switching again.

Preferences accepts one queue limit save at a time. The paired save checks the saved values again under the queue lock. If that read fails, Artery leaves the record in place and refreshes the form. Queue bandwidth announces when a background refresh observes changed limits or can no longer read the queue. Your draft stays in the form. If the paired save has focus when it becomes unavailable, focus moves to the download field. Once a paired write starts, you can keep editing either field. Those edits stay in the form and need another save. Wait for the current save to finish before submitting another save or leaving Preferences. Closing the window can interrupt a save that is still waiting for a refresh or for the worker to start. A write already in progress may finish. Reopen the queue to check the saved values.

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
| Shift+F10 with a transfer row focused | Open actions for that transfer |
| Escape in transfer actions | Close the panel and return focus to the row’s Actions button |
| Escape in Preferences, Activity or transfer details | Return to the previous view |
| Escape during transfer removal confirmation | Dismiss the prompt and return focus to Remove |
| Escape in an add-transfer or creation form | Cancel pending work or return to the previous view |

On macOS, use Command in place of Ctrl.

Activating **Remove** focuses **Cancel**. Cancelling a removal started from a row returns to **Remove** in that transfer’s Actions panel. Press Tab from **Cancel** to reach **Remove transfer**, then Enter or Space to submit the removal. Focus moves to transfer search after submission.

Choose **Search** and enter the absolute path to a trusted local Torznab XML file (up to 256 KiB) and choose **Load results**. Windows requires a fixed local drive. Filter by title, sort and move through four results per page. Marked private results are excluded. Select a release you know is public and choose **Review magnet**. This opens a fresh draft with just the exact topics. Supply the connection details separately. Opening the file and reviewing the draft make no network requests.

**Inspector** reads local metadata and can verify a local regular data file. Queue I/O, inspector verification and preference saves run in a scoped Blood task. Switching paths or leaving the inspector discards obsolete results. Inspector cancellation is checked between pieces, and queue cancellation is checked after the directory scan and between records. An in-progress filesystem call may still finish. A command already written to the queue can still take effect.

## Native frame verification

Run `frames --search-results`, `frames --peer-editor` and `frames --tracker-editor` for local search, direct peer edits and tracker replacement. Use `frames --subscriptions`, `frames --batch-order` and `frames --grouped-labels` to exercise feed controls, queue order and label edits with temporary queues.

Build `blood build frames.main --dev -o frames.exe` separately from the application. Run `./frames.exe` for an isolated temporary queue, or run `./frames.exe QUEUE ID` against a synthetic queue with that ID in the initial viewport. Pass a new, empty directory as a third argument to retain the four queue BMP frames. These capture file names, paths and peer information. Keep captures private.

The checker uses Blood's native offscreen window, host text and GPU readback. It checks pixel variation, activates the peer, tracker and options tabs, edits and discards a download limit, verifies Tab order and compares the resulting frames. It opens Activity with the keyboard, checks its loaded frame and exercises refresh and keyboard jumps using an isolated journal. It exercises Tab, Enter and Escape in Preferences, clicks the bandwidth graph toggle, reloads preferences from an isolated file and checks that a file priority control fits at 760 × 580. It exits nonzero if the graphics host is unavailable. An earlier run on Windows 11 during an authenticated daemon transfer showed one peer advertising all 17 pieces. The 4,194,317-byte payload matched its source after completion.

The isolated run also opens the add-transfer and creation forms at 760 × 580. It adds torrent files with local discovery, peer exchange and persistent DHT discovery, enters a magnet and bootstrap, checks cancellation and return focus, creates a verified v2 torrent, and opens it in Inspector. To exercise an independent loopback fixture, run `./frames.exe --magnet QUEUE URI PEER` for explicit peers, `./frames.exe --pex-magnet QUEUE URI PEER` for peer exchange, `./frames.exe --dht-magnet QUEUE URI BOOTSTRAP` for a snapshot or `./frames.exe --lookup-magnet QUEUE URI BOOTSTRAP` for repeated discovery with an isolated queue. Each command submits the magnet through the offscreen controls and writes the resulting transfer to that queue.

Run `interop desktop-paused BT FRAMES NEW_DIRECTORY` with the CLI and offscreen executables to test both paused modes. The driver starts fresh loopback peers, holds a real queue lease during each submission and reopens the queue after the desktop exits. It compares the saved info dictionary byte for byte and checks that each seed sent zero payload bytes.

Use `./frames.exe --paused-magnet QUEUE URI 127.0.0.1:51492` with a separate `bt seed sample.torrent payload.bin 51492` process. For DHT once, start `bt dht-node storage.snapshot 51490` and `bt dht-seed sample.torrent payload.bin 51492 51490`, then run `./frames.exe --dht-paused-magnet QUEUE URI 127.0.0.1:51490 127.0.0.1:51492`. Use a fresh queue from `bt queue QUEUE init` for each run and keep the queue worker stopped. Create public v1 fixture metadata with `bt create payload.bin sample.torrent` and use the `btih` from `bt inspect sample.torrent` in `magnet:?xt=urn:btih:HASH`. Both modes click **Add paused**, resolve and validate public metadata, and check that the queue saves the expected TCP endpoint and initial pause command with an empty payload and no wake.

At 760 × 580 the checker also opens the removal prompt with Enter, checks that Tab reaches the fully visible confirmation button, and verifies that Escape restores focus without submitting a command.

### Transfer list timings

Run `frames --measure-transfers` without a queue path. The fixture renders the native transfer list at 1120 × 780 with 1, 10, 100, 1,000 and 10,000 synthetic rows. Each size produces 20 CSV samples after two warmup draws. `submit_ns` covers the scene step and submission. `readback_ns` includes any outstanding GPU wait. Both exclude the pixel digest and row checks. The command fails if either warmup page contains an unexpected set of rows or if a measured draw produces different pixels from its reference.

### Scaled transfer accessibility

Run `frames --accessibility` to render a synthetic transfer at four effective scales. The fixture keeps the scene at 760 × 580 logical points and verifies the GPU readback dimensions. It checks the label filter controls, selects an assigned category by keyboard and verifies focus returns to the category button. It opens Queue bandwidth by keyboard and checks semantic names, visible focus and forward and reverse Tab order. It saves the upload ceiling independently, activates **Save both limits** with Enter and reopens the temporary queue to verify the saved upload ceiling.

The same matrix checks the mode status and the keyboard-accessible **Switch speed mode** button. It opens a populated speed schedule from Queue bandwidth, checks the five field names and values, and verifies that Tab exposes fully visible focused controls. It checks that Escape restores focus to the schedule button and then to the Queue bandwidth button in Preferences.

The same run checks the Pieces tab with 400,000 in-memory pieces. It checks semantic text for verification and availability, the jump to the final page, keyboard focus, compact layout, and the rendered change when observations become unknown.

The Files fixture checks focus on entry, Tab to **Files**, Down into the priority list and past padding, and page jumps through padding at both ends. It checks the file path, priority and unsaved state in the semantic tree after a keyboard edit. Escape returns focus to the transfer row without saving. When a refresh removes the open transfer, the checker verifies that focus moves to transfer search.

The public transfer **Options** fixture runs at 760 × 580 and 1120 × 780 logical points at 100%, 150% and 200% effective scale. It checks visible focus and control bounds during Tab and Shift+Tab navigation, including the download and upload limit fields, piece order, first and last piece priority, and transport. It reads the saved limit, piece order, edge priority and transport back from an isolated queue. The edge priority button exposes its On or Off value in Blood’s semantic tree. The 150% runs use window zoom and the 200% runs use a 2× backing surface.

At each size and scale the fixture edits the ratio, both timers and the
stop mode by keyboard. It verifies the first saved ratio of `1.025`, changes
the underlying policy during another edit and checks the conflict notice
and focused retry. After **Save reviewed limits**, the stored policy must
combine the updated ratio of `2` with 60 minutes of seeding, 15 minutes of
inactivity and `MatchAny`. Tab skips controls during a save. Completion
preserves focus when the user has moved elsewhere.

All four headless configurations passed on Windows x64 with Blood 0.0.22 (`#bf91a928`, store `#97d9c993`).

| Effective scale | Headless backing | Window UI scale | Readback pixels |
| --- | --- | --- | --- |
| 100% | 1× | 100% | 760 × 580 |
| 125% | 1× | 125% | 950 × 725 |
| 150% | 1× | 150% | 1140 × 870 |
| 200% | 2× | 100% | 1520 × 1160 |

The checker verifies visible keyboard focus, a stable transfer name and unchecked/checked switch states, and the names and roles of the removal prompt and buttons. It checks row action bounds, opens the panel with Shift+F10, and checks that Escape restores focus. It checks that selection and confirmation actions fit inside the logical viewport and that clicking the selection indicator toggles the row. The keyboard opens the prompt, tabs from Cancel to Remove transfer, and dismisses it with Escape without submitting a request. A second scene uses the same host text metrics and captures Blood’s committed semantic tree through `ui.engine.Backend.access`. Assertions on that tree cover the labels and roles Blood supplies to adapters. Screen-reader narration requires a separate OS-level test.

For Linux, use the [isolated build setup](compatibility/linux-ui.md) with the current revision, set `BLOOD_JOBS` and `BLOOD_THREADS` to 1 in `blood_env`, and run the following in the same shell.

```bash
blood_env build frames.main --dev -o "$run/bin/frames"
mkdir -m 700 "$run"/{home,config,data}
env -u WAYLAND_DISPLAY HOME="$run/home" XDG_CONFIG_HOME="$run/config" \
    XDG_DATA_HOME="$run/data" XDG_CACHE_HOME="$run/cache" XDG_RUNTIME_DIR="$run/runtime" \
    TMPDIR="$run/tmp" BLOOD_THREADS=1 LP_NUM_THREADS=1 \
    VK_DRIVER_FILES=/usr/share/vulkan/icd.d/lvp_icd.json \
    xvfb-run -a -s "-screen 0 1600x1200x24 -dpi 96 -nolisten tcp" \
    "$run/bin/frames" --accessibility
```

On 26 December 2026 UTC, all four effective scales passed on Windows x64 at `97786e6` and on a [Debian 13 X11 guest](compatibility/linux-ui.md) using the corresponding file-priority changes. The Windows and Linux checks also exercised keyboard navigation and the compact layout.

The original 100%, 150% and 200% configurations passed under Ubuntu x86-64 on WSL2 with Mesa Lavapipe and Blood 0.0.22 (`#22a8a91f`, store `#97d9c993`). Xvfb was set to 96 DPI throughout. At [the pinned UI revision](UPSTREAM.md), `pkg/ui/linux/x11_linux.c` initializes X11 backing scale to 1×. The headless branch in `pkg/ui/linux/shell_linux.c` chooses 1× or 2× backing, and `blood_ui_set_ui_scale` clamps independent window zoom to 75%–160%. The checker changes those headless settings without changing desktop DPI. The Linux host compiles with `UI_LINUX_A11Y_ENABLED=0` and omits `CAP_A11Y`, so this run has no Linux AT-SPI tree to query. Windows uses `WM_GETOBJECT` for windowed UI Automation in `pkg/ui/win/shell_win.c`; its headless surface has no HWND. Windows UI Automation at multiple DPI settings and screen-reader narration remain unverified.

For a complete desktop-to-runner restart test, pass the absolute frame checker path to `interop routed-magnet BT NEW_DIRECTORY 4|6 FRAMES`. Use a fresh directory for each address family. Windows 11 x64 and Ubuntu x64 under WSL2 (Xvfb with software Vulkan) both admitted a hybrid magnet through the native form, stopped during a silent lookup, and [recovered data from a different seed](protocol/dht.md#persistent-queue-jobs). Each copy matched all 870,015 bytes.

## Verification

The Windows 11 x64 desktop and frame checker build with Blood 0.0.22. The isolated frame run exercised the Preferences focus order, theme change, mouse toggle, preference reload and file layout at 760 × 580. Desktop tests also covered failed saves, malformed files, cross-queue sort order and pending file edits.

Windows 11 x64 with Blood 0.0.22. Windows UI Automation and keyboard input exercised a 32-transfer local queue made by the CLI. The window mounted seven transfer rows at its default size. Sorting, selection, compact rows, the Category column, the light theme and Home/End worked. The CLI confirmed the download limit saved in Preferences. A 36-file torrent also passed a keyboard jump to the last file and a saved priority change, which the CLI read back.

Independent Windows CLI processes transferred a 700,013-byte fixture over IPv4 loopback. The SHA-256 of the received bytes matched the source, and a separate native desktop process verified that image against the torrent. Blood scene tests route a wheel event through the rendered list and verify that keyboard focus follows rows mounted after a jump.

`interop queue-pex BT DAEMON NEW_DIRECTORY FRAMES` also exercises the magnet form against an independent TCP seed. Windows 11 x64 and Linux X11 under Xvfb both saved only the explicit bootstrap and matched the source metadata for a hybrid magnet.

On Windows 11 x64 build 26300 with Blood 0.0.22, the offscreen add form resolved a v1 magnet through a direct peer and a hybrid magnet through a separate Artery DHT fixture. The seeder and queue runner were separate Artery CLI processes from the same checkout. Both loopback transfers matched all 700,013 source bytes and passed recheck using the queued metainfo. Desktop tests created and verified v1, v2 and hybrid torrents from both file and directory sources, preserved existing output, and cancelled a stalled metadata handshake before it could try the next peer.

On Linux, native windows opened, resized and closed under [X11 and Wayland with software Vulkan](compatibility/linux-ui.md). macOS, trackpad momentum and screen-reader narration remain unverified. Closing the window joins its worker and may wait for a filesystem call.
