# Integrated VPN client

Draft requirements for the first release. See the [architecture candidates](../../docs/architecture.md).

## User scenarios

- Windows users can bind a loopback UDP listener without enabling a VPN. An existing UDP application exchanges datagrams through an authorized destination without creating a virtual interface.
- Windows users can instead connect an integrated VPN. An unprivileged UI controls a restricted service. Reject unauthorized requests and restore owned routes and DNS changes on stop or failed setup.
- Android and iOS users can connect an embedded WireGuard tunnel and close the UI. Verify continuous bidirectional traffic while locked on a real device and controlled shutdown on system request.

## Acceptance

Start with one profile, one peer and one authorized UDP destination per tunnel. Validate inputs before changing system networking. Keep credentials in protected OS storage. Report proxy connection, association acceptance and peer activity separately. Never log keys, tokens or packet contents.

Test bad credentials, denied destinations, DNS failure, socket preparation failure, sleep, handoff, peer outage, MTU reduction and repeated start and stop. Reject oversized traffic explicitly. Keep queues bounded. Never route the transport through its own virtual interface or silently fall back to a direct WireGuard endpoint. Verify the intended routing and DNS policy during reconnect before release.

Define the supported profile format, outage policy, measured resource limits and platform prerequisites before claiming production support. Multiple peers and a custom MASQUE implementation are outside this first scope.
