# 0028. Isolated Windows picker verification

Keep verification imports in a standalone Blood package outside the application workspace. Build it with a byte-for-byte copy of `picker_windows.blood`. Keep its window and dialog operations on a fresh desktop attached only to the probe thread. Create an unnamed owner window from the built-in `STATIC` class. Restore the thread's desktop and close the disposable desktop after destroying the owner. Bound the process lifetime from the launcher.

A Win32 desktop shares Explorer folder history, the user profile, and network access with the current user session. On a shared host, call `GetOpenFileNameW` only with a malformed structure size, which the API rejects before constructing a dialog. Verify the real error code and use a controlled response at the `WindowsFileDialog` service boundary to exercise the production adapter with a synthetic Unicode path and a real change to the probe process's current directory. Blood 0.0.22 permits replacement layers only on regular Blood services, so keep `WindowsPicker` as the native extern service underneath this boundary.

Reserve native cancel and selection for a disposable Windows environment with its own profile and disabled networking. The probe grants no registry or network access and does not extend the desktop application's imports.
