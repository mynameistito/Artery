# 4. Opt-in local management over HTTP

Share the same Blood command implementation between the stdio host and the queue daemon. The queue lock is acquired before listening and held until the listener drains. Use the first-party HTTP server on IPv4 loopback with finite connection, request, read, write and drain limits. A plain queue starts no administrative network service.

Require a separately generated 256-bit local key on every HTTP request. The operator chooses a protected file and explicitly grants control on startup. Generate the key with the operating system random source, compare fixed-size bytes with the first-party constant-time helper and never put the value in arguments or logs. Reject ambient browser credentials and unexpected hosts. HTTP here is restricted to the trusted machine. Neither traffic secrecy nor a remote server identity is provided. The experimental crypto and TLS implementation remains a production blocker.

Keep the filesystem control plane for trusted offline operations. An HTTP capability grants no general local path access. Support only bounded, audited mutations. A failed HTTP request must not stop transfers. An unexpected listener failure must not quietly leave a partially initialized management mode running.
