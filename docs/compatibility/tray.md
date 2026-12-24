# Windows system tray and completion notifications

On Windows 11 x64, open **Preferences**, then use **Show tray icon** under **Windows system tray**. Enable **Show Windows completion notifications** to receive silent notices for newly finished downloads in the open queue. Both settings start off and are saved for the current user. Tab moves between controls and Enter or Space changes a setting. The existing in-app notice setting is independent.

Windows may place the icon in the taskbar overflow. Its tooltip reports whether Artery has opened a queue or had trouble reading it. The icon has no click or menu actions. Close Artery from its window. Turning off the tray or closing Artery removes the icon. Turning off Windows notices while leaving the icon enabled dismisses the active balloon when the shell supports removal. If the Windows shell is unavailable, Artery retries icon registration without replaying notices.

The first snapshot establishes a baseline when opening a queue or enabling notices. Artery requires a verified completion after an observed download of the same job revision. It skips jobs already seen complete in the current queue, repeats, recheck-only transitions and results from a previously selected queue. Downloads that start and finish between refreshes may be missed. Windows receives generic text with no job names, paths, identifiers, labels, counts or peer information. Windows controls the presentation and may suppress a notice.

The controls are available on Windows x64. Linux retains the in-app notices. [ADR 0026](../adr/0026-windows-queue-tray.md)

On Windows 11 x64, Blood 0.0.22 built the desktop and frame checker and passed all 33 desktop tests. The offscreen run toggled both Windows settings and reloaded preferences. A controlled shell service exercised recovery and notice suppression. Live Explorer icon presentation and notification delivery have not been verified.
