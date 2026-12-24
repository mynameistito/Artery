# Management over stdio

Run `management api QUEUE` in a trusted local child process with a private pipe. Each line contains one UTF-8 JSON-RPC 2.0 request, at most 64 KiB. No batch, network listener or HTTP compatibility mode. The default capability is read-only.

```json
{"jsonrpc":"2.0","id":1,"method":"v1.list","params":{}}
```

Use a returned lowercase id for per-job calls.

| Method after v1. | Parameters | Result |
| --- | --- | --- |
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

Launch with `--control` to enable mutations. Only `--control TORRENT PEERS` permits add, and only for that exact ID. Mutations record a request under QUEUE/audit before acting. A log entry does not establish success. No removal or payload deletion tool exists.

For MCP use `management mcp QUEUE` with the same optional arguments. Send initialize, notifications/initialized, tools/list and tools/call using [MCP stdio 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports). Tool names omit v1. Results are JSON in text content. The launching process and directory ACLs establish trust. Never forward the pipe to a network socket.
