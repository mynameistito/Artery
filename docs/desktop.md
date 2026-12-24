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

Open **Files** and select **Peers and pieces** for current download inventories and availability across up to 16 ranges. The tab keeps pending priority edits. Configured endpoints are shown separately. Changing views or closing the desktop leaves the daemon running.

**Preferences** controls light or dark appearance, row density, transfer columns and the bandwidth graph for the current session. The queue bandwidth limit is saved with the queue and applies on the next start or resume. When the host supports setting native window chrome, it follows the selected appearance. Blood 0.0.22 does not expose the OS appearance preference or change notifications, so Artery opens in dark mode and offers an explicit light option.

| Shortcut on Windows | Action |
| --- | --- |
| Ctrl+1 / Ctrl+2 / Ctrl+, | Transfers / Inspector / Preferences |
| Ctrl+F | Focus transfer search |
| Ctrl+R | Refresh the queue |
| Ctrl+A with a transfer row focused | Select all matching transfers |
| Escape in the file view | Back to transfers |

**Inspector** reads local metadata and can verify a local regular data file. Queue I/O and inspector verification run in a scoped Blood task. Changing paths or sections discards obsolete results. Inspector cancellation is checked between pieces, and queue cancellation is checked after the directory scan and between records. An in-progress filesystem call may still finish. A command already written to the queue can still take effect.

## Native frame verification

Build `blood build frames.main -o frames.exe` separately from the application. Run `./frames.exe QUEUE ID` against a synthetic queue with that ID in the initial viewport. Pass a new, empty directory as a third argument to retain the three BMP frames. These capture file names, paths and peer information. Keep captures private.

The checker uses Blood's native offscreen window, host text and GPU readback. It checks pixel variation, activates the selected row and peer tab with keyboard events, and requires different frames for the overview, files and peer views. It exits nonzero if the graphics host is unavailable. A run on Windows 11 during an authenticated daemon transfer showed one peer advertising all 17 pieces. The 4,194,317-byte payload matched its source after completion.

## Verification

Windows 11 x64 with Blood 0.0.22. Windows UI Automation and keyboard input exercised a 32-transfer local queue made by the CLI. The window mounted seven transfer rows at its default size. Sorting, selection, compact rows, the Category column, the light theme and Home/End worked. The CLI confirmed the download limit saved in Preferences. A 36-file torrent also passed a keyboard jump to the last file and a saved priority change, which the CLI read back.

Independent Windows CLI processes transferred a 700,013-byte fixture over IPv4 loopback. The SHA-256 of the received bytes matched the source, and a separate native desktop process verified that image against the torrent. Blood scene tests route a wheel event through the rendered list and verify that keyboard focus follows rows mounted after a jump.

macOS and Linux native hosts, trackpad momentum and screen-reader narration remain unverified. A window close joins its worker and may wait for an outstanding filesystem call.
