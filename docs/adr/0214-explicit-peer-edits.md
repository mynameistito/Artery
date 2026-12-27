# 0214. Replace explicit peers on a queued download

A local operator may replace the ordered list of up to eight numeric peer
endpoints on an existing public direct TCP or uTP download. Bare ports keep
their IPv4 loopback meaning. The replacement must pass the queue IP filter
in full. The runner continues to apply its own dial policy.

Use the command lock to validate the saved job, metadata, status and
replacement before atomically publishing an incremented job revision. Publish
the existing wake hint after commit. Identical parsed endpoint lists need no
publication. Keep the job action, transport, wire identity and other fields,
along with the payload, status and metainfo.

Refuse private, removed, completed, relocated and unsupported discovery or
proxy jobs. The command uses local filesystem access and leaves network work
to the queue runner.
