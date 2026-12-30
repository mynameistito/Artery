# 2. Share a private queue between local processes

Accepted for development. The daemon owns transfer execution. The CLI, desktop and stdio service use the same Blood validation and command functions. Atomic replacement prevents partial JSON reads. Revisions identify superseded work. Hash directories keep display names out of queue paths.

This choice permits offline submission and keeps transfers alive when the UI closes. It requires exclusive directory access by one trusted OS account. There is no request serialization between writers, and readers must tolerate stale status. Keep remote access disabled. Replace filesystem commands with authenticated, serialized local IPC before multi-user use. Retain versioned snapshots for restart recovery.
