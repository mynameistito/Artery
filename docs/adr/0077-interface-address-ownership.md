# 0077. Revalidate the source address of a bound connection

[ADR 0027](0027-interface-binding.md) sets a kernel interface option and binds a numeric source address. An address can subsequently disappear or move. A socket can retain its endpoint through either change. An accepted TCP write can also remain queued until the address returns.

Keep both kernel controls. For `--interface`, require the exact address on the selected interface at startup and when opening another outbound socket. Recheck ownership during use. A missing address, changed device identity, unavailable result or failed readback must prevent further application traffic on the affected socket. Never reconnect without the requested binding. Preserve loopback administration during an outage.

## Platform evidence

- On Linux, compare the kernel's device name for the bound index with the startup name. Use a bounded, read-only [route netlink address dump](https://docs.kernel.org/netlink/specs/rt-addr.html) in the process network namespace. Require a matching index, address family and local address. [Linux address attributes](https://github.com/torvalds/linux/blob/v6.18/include/uapi/linux/if_addr.h) distinguish the local endpoint from the remote address of a point-to-point link. Reject malformed, incomplete or interrupted dumps. Keep the system calls behind the existing Blood libc capability.
- On Windows, capture the [interface LUID](https://learn.microsoft.com/en-us/windows/win32/api/netioapi/nf-netioapi-convertinterfaceindextoluid) for the selected index and query the exact [unicast address entry](https://learn.microsoft.com/en-us/windows/win32/api/netioapi/nf-netioapi-getunicastipaddressentry) with IP Helper. Limit the new foreign calls to read-only queries in a typed Blood service. Check the returned interface and address state. Review the package inputs and exercise the native layout on Windows.

Blood 0.0.22's public local address list drops interface identity and IPv6 addresses. Replace the platform queries when the first-party API can provide the same evidence. Keep all application and test logic in Blood.

## Limits

This is a check at the application boundary. The kernel can send queued packets, ACKs and retransmissions. A change between a check and an operation, a transient outage between observations or reuse of the same interface identity may go undetected. System-wide VPN enforcement requires separate egress controls. Test with synthetic data on isolated loopback networks, including removal during established transfers and a fresh pinned retry after restoration.
