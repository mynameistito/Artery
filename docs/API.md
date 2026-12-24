# Artery management API

## Loopback HTTP

Generate a key in an access-controlled directory. On Windows restrict the directory ACL to the daemon and client account. On Unix the key must have no group or other permissions. Use a new file each time and keep it outside the queue. The daemon loads the key once.

```text
bt queue jobs init
bt keygen local.artery-key
arteryd queue jobs 2 --api 51922 local.artery-key
```

From another terminal run `bt rpc 51922 local.artery-key list`. Pass an optional JSON object as one final argument. For example, under PowerShell use `bt rpc 51922 local.artery-key set_limit '{"bytesPerSecond":1048576}'` after enabling control.

Append `--control` to the **daemon** arguments for mutations. Append the torrent file and peer list after that flag to permit adding one approved torrent by ID. With no `--api` the daemon starts no HTTP service. Ordinary queue commands continue to work. To shut down a read-only listener use `bt queue jobs stop`.

The HTTP endpoint accepts one JSON-RPC request with an ID per POST to `http://127.0.0.1:51922/api/v1/rpc`. Supply `Authorization: Bearer <key file contents>` and `Content-Type: application/json`. The Host must match the numeric address and port. Content is limited to 64 KiB. No chunked requests, browser credentials, origins, query tokens or redirects. HTTP 401 indicates a missing or invalid key. HTTP 200 can carry a JSON-RPC error. Treat the listener as experimental on trusted machines only. A hostile process that binds the chosen port before the daemon can impersonate the listener and steal the key. Never forward this port or enable it on shared untrusted hosts.

## Stdio and methods

Run `management api QUEUE` in a trusted local child process with a private pipe. Each line contains one UTF-8 JSON-RPC 2.0 request, at most 64 KiB. Both transports default to read-only and accept individual requests.

```json
{"jsonrpc":"2.0","id":1,"method":"v1.list","params":{}}
```

Use a returned lowercase id for per-job calls.

| Method after v1. | Parameters | Result |
| --- | --- | --- |
| server | none | Application name, API version and control and listener flags |
| list | none | Saved rows |
| stats | none | `jobs`, `verifiedBytes`, `totalBytes`, and `uploadedBytes` across listed jobs. Totals exceeding the unsigned 64-bit range return an error |
| health | none | Whether the queue daemon lock is held |
| status, files, peers | id | Saved row, file layout or configured endpoints |
| uploaded | id | Persisted upload bytes as an integer. Defaults to zero for jobs without a saved counter |
| labels, priorities | id | Category and tags or rank string |
| limit | none | Queue download payload limit in bytes per second |
| set_limit | bytesPerSecond | Authorized update effective at next start or resume. Use integer 0 for unlimited or 32768 through 1099511627776 |
| pause, resume, recheck | id | Accepted command, applied asynchronously |
| label | id, category, tags | Replaces both fields. Tags are comma-separated, at most 16. Each label is at most 64 UTF-8 bytes |
| priority | id, ranks | Stores ranks for next resume, in files order |
| selection | id | Current saved mode, `rarest` or `sequential` |
| set_selection | id, mode | With control permission, saves the mode for the next start or resume |
| add | id | Enqueues startup-approved metadata and peers |
| remove | id | HTTP control only, removes the job while retaining its image |
| shutdown | none | HTTP control only, requests a cooperative stop |

Launch with `--control` to enable mutations. Only `--control TORRENT PEERS` permits add, and only for that exact ID. Mutations record a request under QUEUE/audit before acting. A log entry does not establish success. The MCP catalogue excludes server, remove and shutdown. No transport offers payload deletion.

For MCP use `management mcp QUEUE` with the same optional arguments. Send initialize, notifications/initialized, tools/list and tools/call using [MCP stdio 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports). Tool names omit v1. Results are JSON in text content. The launching process and directory ACLs establish trust. Never forward the pipe to a network socket.
