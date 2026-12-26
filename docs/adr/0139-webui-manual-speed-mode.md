# 0139. Bound WebUI speed mode changes to the saved UTC schedule

The qBittorrent controller at a423f85 accepts a mode integer and toggles the
session's current mode. Artery accepts the explicit form values 0 and 1.
Both writes require the authenticated compatibility listener with control
enabled. A successful request uses the existing bounded queue audit.

An alternate selection requires a valid saved rule. An override chooses one
of the two configured profiles until the next UTC transition of that rule.
It is stored atomically with the rule under the queue command lock. Schedule
edits and settings restores clear the override. Settings backups retain the
schedule and rates. Overrides are evaluated only within their recorded UTC
interval, with the start inclusive and the next scheduled transition exclusive.
The interval is bounded to one week and never supplies rates of its own.
