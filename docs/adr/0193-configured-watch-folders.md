# ADR 0193. Configured watch folders

Run `bt queue ROOT watch-config PATH` in the foreground against a running
queue. It polls every two seconds and stops when the queue stops. Configuration
is loaded once per invocation. The existing `watch DIRECTORY PEERS` command
retains its interface.

The UTF-8 file starts with `artery-watch-v1` on its own line. Add one to eight
rows with the inbox path, peers, initial state, category and tags in that
order. Separate the five fields with literal tabs.
The example uses bare TCP ports, which select IPv4 loopback.

```text
artery-watch-v1
C:/operator/incoming/review	51780	paused	Review	manual,batch
C:/operator/incoming/ready	51781	queued	Ready	automatic
```

Use absolute local inbox paths. On Windows, use drive paths with either slash
style. On POSIX, use paths starting with `/` for the queue, config and
inboxes. Supply a comma-separated peer list using the existing queue endpoint
syntax. Category and tags may be empty. An empty tag field still needs its
preceding tab. Tags are comma-separated. The config must be a singly linked
regular file of at most 32 KiB and accepts LF and CRLF.
Unknown versions, extra columns, blank rows, invalid labels, invalid peers,
unsafe paths, and overlapping directories refuse the configuration.

The queue, config, inboxes and their ancestors must remain under operator
control. Directory aliases and nesting are checked with filesystem identity
in both directions, including against the queue. Symlinks and junctions
are refused. Windows uses the existing fixed NTFS directory checks.

Each folder allows 1,024 directory entries and eight stable admission attempts
per poll. Only ordinary, singly linked `.torrent` files are considered.
Two matching observations are required. Input files stay in place. The watcher
prints the existing JSON import report for each nonempty folder report, in
configuration order. The first successful publication wins when multiple
folders contain the same torrent. Existing jobs, including removed jobs,
retain their saved peers, labels and state.

Admission uses the queue import command lock and staged directory rename.
The initial job journal, snapshot and labels are written before publication.
An interrupted stage stays invisible, and a published paused job recovers
from its saved pause instruction. Configuration supplies all watch policy.
Sidecar resume files, torrent tracker URLs and embedded discovery hints grant
no authority. Stable observations limit partial writes under cooperative local
ownership. Keep the directory mappings stable while the watcher runs.
