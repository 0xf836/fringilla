# Fringilla contributor guide

- Consult the [specification](specs/001-integrated-vpn-client/spec.md) and [architecture](docs/architecture.md). This is a design-stage project. Check that manifests and scripts exist before running them.
- Keep WireGuard integration, profile validation, platform services, routing, DNS and secure storage here. Consume the documented Remora client API. Report missing behavior with the tested revision, reproducer, required outcome and compatibility impact.
- Keep platform privileges narrow. Bound queues, callbacks and shutdown. Test route loops, leaks, revoke, handoff and cleanup. Require security review of credentials, unsafe code, FFI and privileged operations.
- Record architectural decisions and verification limits. Separate cross-compilation, simulation and real-device evidence. Keep unverified tasks open. Use English and omit credentials, identifying paths, raw traces and private references.
- Check Git status and diffs before editing. Preserve unrelated work. Stage only explicit paths. Do not commit or publish without authorization. Use a reviewer only on explicit request and keep it read-only.
