# Project GHOST - privacy architecture and delivery requirements

[Product overview](../README.md) · [Four operating modes](operating-modes.md) · [Installed layout](installed-layout.md) · [Recorded verification](verification-summary.md)

Project GHOST coordinates a prepared security workstation so an operator can select an appropriate profile with one command. Privacy depends on the actual platform, transport, application, identity and operating practices. ECS records these boundaries for the delivered system.

## Baseline and upgrade status

| Capability | Status |
| --- | --- |
| NordVPN integration | Implemented; default tested VPN provider in the supplied ECS baseline. |
| Tor integration | Implemented. |
| obfs4 bridge support | Implemented; bridge endpoints and secrets remain private. |
| Fail-closed network protection | Implemented for the configured profile boundary. |
| DNS leak-prevention controls | Implemented for the configured profile boundary. |
| Fingerprint-related profile controls | Implemented for supported settings; browser/application behaviour requires its own assessment. |
| Direct Tor without an added VPN layer | Required by the updated Tor/.onion privacy delivery specification; revised routing requires deployment validation. |
| Dedicated private bridges | Committed implementation upgrade; implementation and independent validation pending. |
| Gateway/workstation isolation | Committed architectural upgrade; implementation and independent validation pending. |
| Alternative VPN providers | Integration option; compatibility and security validation required. |

The documented v1.8 final test was recorded on 4 December 2026. Its 37-check result and four profile passes remain attached to that original configuration. They are not reused as test results for the upgrade rows above.

## VPN provider flexibility

**Project GHOST uses NordVPN as its default tested VPN provider. Customers may use alternative compatible VPN providers, subject to integration and security validation.**

ECS checks the actual provider integration with authentication, DNS, permitted routes, reconnect behaviour, fail-closed controls, application compatibility, profile transitions and recovery. Credentials, account configuration and provider-specific deployment values remain private.

## Separate transport roles

| Workflow | Delivery requirement |
| --- | --- |
| WHITE GRAY | Retain the documented hardened-workstation role and agreed normal transport. |
| GHOST BLACKBOX | Retain the VPN-based authorised assessment path. |
| GHOST BLACKBOX TOR | Selected Tor applications use the approved direct Tor path; non-Tor assessment traffic remains a distinct VPN path. Verify the Tor transport is not itself routed inside that VPN. |
| GHOST TOR | For Tor/.onion privacy access, use direct Tor or its approved bridge transport without an added VPN layer, with fail-closed enforcement for covered traffic. |

The direct-Tor rows specify the updated delivery requirement. Their actual routing, failure behaviour and persistence must be validated after implementation. Simply selecting a Tor proxy in an application does not establish its upstream transport or the workstation-wide enforcement boundary.

The [Tor Project's VPN guidance](https://support.torproject.org/tor-browser/general/vpn-with-tor/) explains why combining VPN and Tor requires careful configuration. ECS selects the transport against the agreed threat model and records the actual tested path.

## Isolation and bridge upgrades

**Gateway/workstation isolation:** separate the application workstation from the network-enforcement role. The design must define their trust boundary, allowed communications and administration path, with tests showing that the workstation cannot directly bypass the agreed gateway policy. Installation, privileges, lifecycle and recovery are part of the acceptance record.

**Dedicated private bridges:** evaluate and provision an appropriate private bridge arrangement, keep endpoint and access values private, and test availability, fail-closed behaviour, rotation and recovery. A private bridge is a controlled transport dependency, not a blanket anonymity claim.

Both are committed upgrades awaiting implementation and independent validation. Deployment-specific addresses, topology details, account information and secrets are supplied only through the private delivery documentation.

## Privacy boundaries

- The v1.8 documented GHOST TOR boundary covers the selected desktop user's supported TCP/DNS traffic. Root/system services remain outside that user-level boundary until a revised architecture is implemented and tested.
- Fail-closed protection, DNS handling and IPv4/IPv6 behaviour must be tested for each relevant identity, application and network path.
- Network identity settings, a VPN address and browser-fingerprint protections have different purposes. Preserve Tor Browser's supported default protections and assess application behaviour separately.
- Personal accounts, cross-session identifiers, downloaded content, endpoint compromise and operational mistakes remain relevant to the agreed privacy model.
- Public material contains generic component roles, approved imagery and sanitised result summaries. Credentials, bridge/server values, machine identities, raw logs and client evidence stay private.

## Delivery and acceptance

1. **Read-only baseline:** record the actual workstation build, profiles, interfaces, service dependencies, effective rules and existing verification results before architectural changes.
2. **Agreed implementation:** apply the selected routes, bridge or isolation changes with a recovery plan, preserving required workstation hardening, assessment tools and performance.
3. **Enforcement tests:** exercise permitted activity and denied bypass/fallback from the relevant user and privilege boundary. Correlate DNS, route, firewall and service observations.
4. **Failure and persistence:** retest loss of Tor/VPN/gateway connectivity, profile transitions, restart, relevant updates and restoration; confirm required functions and rollback/recovery.
5. **Document the delivered build:** record new readiness measurements, exceptions and support ownership; revise the handbook and assessment report to match verified results.

ECS distinguishes a documented requirement, an implemented configuration and a validated outcome. Each delivered build carries its own applicable records.
