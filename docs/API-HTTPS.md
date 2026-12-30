# HTTPS management for controlled tests

`arteryd queue ROOT [SLOTS] --api-https-test IP:PORT DNS:PORT CERTFILE TLSKEYFILE KEYFILE [--allow-non-loopback] [--control [TORRENT PEERS]]` starts the TLS 1.3 management listener. The numeric bind must be canonical IPv4 with an explicit port from 1024 through 65535. The authority is a lowercase DNS name with the same explicit port. Supply a server certificate for that name. A bind outside 127/8 requires `--allow-non-loopback` and an isolated test environment. Use a fresh WSL2 user and network namespace with only `lo` enabled and no public or LAN route to test that option.

Provide a leaf-first PEM certificate chain, an unencrypted PEM private key and the 64-character bearer key created by `bt keygen`. Keep all three files outside the queue in an account-private directory. The daemon rejects final symlinks and multiple hard links, and requires owner-only Unix mode bits. Restrict the directory and file ACLs on Windows. The daemon loads the files once at startup. Restart with new paths for rotation.

The listener serves HTTP/1.1 `POST /api/v1/rpc`, using the [v1 methods and permissions](API.md#stdio-and-methods). Every request requires `Authorization: Bearer` and the exact configured `Host`, including the port. Use `Content-Type: application/json`. It rejects query strings, browser origins and cookies. Read-only is the default. `--control` enables audited mutations. Poll `v1.events` for events. This mode only serves v1 RPC, and the CLI's `bt rpc` still targets the separate loopback HTTP mode.

On a trusted test machine, create a private directory and launch a daemon for an empty queue. The following shell example uses a temporary self-signed P-256 certificate and a fresh key.

```sh
umask 077
trial=$(mktemp -d)
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 \
  -noenc -days 1 -subj /CN=artery.test -addext basicConstraints=critical,CA:FALSE \
  -addext subjectAltName=DNS:artery.test \
  -keyout "$trial/tls-key.pem" -out "$trial/cert.pem"
bt queue "$trial/jobs" init
bt keygen "$trial/api-key"
arteryd queue "$trial/jobs" 1 --api-https-test \
  127.0.0.1:51922 artery.test:51922 "$trial/cert.pem" "$trial/tls-key.pem" "$trial/api-key" &
daemon_pid=$!
```

After the daemon starts, direct the name to loopback and trust the certificate for this request. Pass the bearer header on standard input to keep it out of the command arguments.

```sh
printf 'Authorization: Bearer %s\n' "$(cat "$trial/api-key")" |
  curl --noproxy '*' --http1.1 --cacert "$trial/cert.pem" \
    --resolve artery.test:51922:127.0.0.1 -H @- \
    -H 'Content-Type: application/json' \
    --data '{"jsonrpc":"2.0","id":1,"method":"v1.list","params":{}}' \
    https://artery.test:51922/api/v1/rpc
bt queue "$trial/jobs" stop
wait "$daemon_pid"
```

The listener allows up to eight concurrent connections and sixteen requests per connection. The TLS handshake deadline is three seconds. HTTP request and write deadlines are five seconds each, with a two-second read-progress deadline and a 64 KiB request body limit. Cooperative queue shutdown allows one second of listener draining.

Use per-request test trust and validate the server name before transmitting the bearer key. Blood 0.0.22 TLS is unaudited. This mode is limited to controlled tests.

## Local verification

Windows 11 x64, Blood 0.0.22, OpenSSL 4.1.0 and curl 8.23.0 with Schannel exercised this listener on loopback at revision `6607028`. A one-day P-256 certificate for `artery.test` was trusted for individual requests. The client used a static loopback resolution. No trust store changed.

A wrong bearer returned 401. A browser origin and an unexpected Host each returned 403. A valid server request, a limit change and shutdown returned 200. The local CLI read back the new 77,331 B/s limit. The daemon exited successfully with two mutation audit entries.

The isolated Linux run covered the IPv4 bind opt-in using a documentation address assigned to loopback, client trust checks, request refusals, timeouts, the connection cap and shutdown. Neither run establishes security on a public network.
