# 0216. Approve several public downloads at startup

A single management process can admit up to eight public torrents, each
with its own list of one to eight numeric unicast peers. Repeat the existing
`TORRENT PEERS` pair after `--control` or local MCP `--allow add`. An empty
list leaves admission disabled. Keep connected MCP approval on the daemon.

Read and validate the full list before serving. Keep the parsed metadata
and endpoints in memory so later file replacement cannot change the grant.
Bound the combined canonical metainfo to 8 MiB. Reject duplicate IDs,
overlapping v2 aliases, private torrents, incomplete pairs and invalid
endpoints. Show only whether additions are available in discovery.

One request still admits one job. Native clients supply the full queue ID.
For WebUI magnets all exact topics must select the same approval. No request
can change the peer list, specify a path or supply metainfo. Resolve the
grant before audit and enqueue. Keep the existing control, tool scope, queue
filter, category permissions and audit checks.
