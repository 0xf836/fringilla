# Proposed architecture

A shared Rust engine would coordinate a WireGuard backend, profiles, statistics and a Remora datagram adapter. Remora owns the outer connection and authentication. The adapter maps one peer to one authorized target. Keep the VPN private key out of the transport. Keep the proxy origin and TLS identity separate from the remote UDP target.

Evaluate [GotaTun](https://github.com/mullvad/gotatun) with an in-memory adapter to avoid a loopback port and repeated FFI calls. Compare [official WireGuard components](https://www.wireguard.com/embedding/) over loopback if integration cannot preserve bounds or lifecycle guarantees. Neither backend is qualified. Select a pinned Remora dependency only after verifying its public API. A clean checkout must resolve it without local path overrides.

Use native applications for settings, permission flows and system lifecycle. Evaluate UniFFI for control and statistics. Batch unavoidable IP packet crossings. Keep QUIC and WireGuard datagrams away from UI callbacks.

| Platform | Proposed integration | Required verification |
| --- | --- | --- |
| Windows | Wintun, restricted service IPC and native UI | Service permissions, route exclusion, independent unprivileged listener and cleanup |
| Android | Kotlin, VpnService and protected outer sockets | Protection before every connection, foreground service, handoff and revoke |
| iOS | SwiftUI and a Packet Tunnel Provider hosting the engine | Documented PacketFlow exchange, extension budget, device lock and stop |

Before selecting a backend, demonstrate two-way peer traffic over a synthetic transport. Check cancellation, resource ceilings and licenses. Follow with an authorized end-to-end Remora trial. Record exact revisions and observed limitations.
