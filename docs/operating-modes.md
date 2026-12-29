# Project GHOST - operating modes

[Return to the product overview](../README.md)

## One-command activation on the prepared workstation

Project GHOST is operated from the ECS-preconfigured environment. Its components, supported applications and profile configuration are prepared during provisioning. Choose the mode for the authorised task, run its command and review the reported status.

| Command | Profile |
| --- | --- |
| `white gray` | WHITE GRAY |
| `ghost blackbox` | GHOST BLACKBOX |
| `ghost blackbox tor` | GHOST BLACKBOX TOR |
| `ghost tor` | GHOST TOR |

`ghost` displays the current profile and choices. `ghost mode` reports the current profile. `ghost status` runs the program's current-state checks. The local manuals are available through `man ghost` and `man white`.

## WHITE GRAY

This is the ordinary hardened workstation for everyday, whitebox and graybox work. In the current documented configuration, the hardware MAC, normal local identity and local time zone are restored. Tool User-Agents use their normal defaults, shell history is retained and the profile supports terminal recording control.

Use this state when the engagement expects a normal, identified workstation or when returning from another profile. The documented return time is approximately 20 seconds; it is a profile-return measurement, not a boot-time promise.

## GHOST BLACKBOX

This mode applies the Ghost assessment environment while using the VPN transport. It coordinates a Ghost-session network identity, profile locale/time zone, selected tool User-Agent handling and supported sensor-state changes. Its new-terminal environment follows the profile's history and recording rules.

The documented mode was ready in approximately 7 seconds. Required target permissions, operating windows and client coordination remain part of the assessment scope.

## GHOST BLACKBOX TOR

This mode adds selective Tor connectivity to the Blackbox environment. Chosen applications can use the configured Tor route; other assessment traffic continues using the VPN route. The two paths are deliberately distinct.

The documented example was ready in approximately 60 seconds. Select applications and traffic paths according to the permitted engagement and application compatibility.

## GHOST TOR

The profile redirects the covered desktop user's TCP and DNS traffic through Tor. Its enforcement blocks unsupported traffic instead of allowing that traffic to use another route. Root and system services are outside this user-level boundary; they use their configured transport.

Tor's protocol and application constraints still apply. The documented final run reported readiness in 26 seconds. The local status checks and actual connection behaviour identify the current state.

## VPN provider options

**Project GHOST uses NordVPN as its default tested VPN provider. Customers may use alternative compatible VPN providers, subject to integration and security validation.**

An alternative provider must be checked with the selected profile, authentication and reconnect behaviour, DNS, IPv4/IPv6 paths, fail-closed rules, restoration and required assessment applications. Provider compatibility is recorded for the actual delivered configuration.

## Updated Tor routing requirements

For Tor/.onion privacy access, the updated delivery specification uses **Tor directly, without a VPN layer**. This is a routing requirement for the upgraded deployment; it is not inferred from the v1.8 screenshots or their recorded readiness times.

- **GHOST TOR:** the Tor transport must use the approved direct Tor or bridge path. The profile must prevent covered traffic from falling back to clearnet if that path fails.
- **GHOST BLACKBOX TOR:** selected Tor applications require the approved direct Tor path. Non-Tor assessment traffic is a distinct VPN path. The delivered configuration must demonstrate that its VPN policy does not also carry the Tor transport.
- **WHITE GRAY / GHOST BLACKBOX:** retain their agreed hardened-workstation or VPN-assessment role. A direct-Tor requirement does not remove VPN use from these non-Tor workflows.

DNS and supported traffic must remain inside the intended path. Unsupported traffic is blocked at the defined boundary, and privileged/system-service behaviour is recorded separately. Application settings and identifiers require their own review; transport routing alone does not establish complete anonymity.

The revised paths, dedicated private bridges and gateway/workstation isolation require implementation and new validation records before being described as validated. [Privacy architecture and acceptance requirements](privacy-architecture.md) describes the delivery boundaries.

## Transition and restoration

The v1.8 documentation describes coordinated VPN hand-over where a network transition is needed. A Ghost session retains its session MAC across Ghost-profile changes, avoiding an unnecessary link reconnection for each such switch. Returning to WHITE GRAY restores the normal configuration recorded for the workstation.

Use the named program interfaces for normal operation and review the status after a transition. Configuration changes, updates and recovery work follow the documentation delivered for the actual workstation.

## Information shown publicly

The public examples use the verified command names and sanitised screenshots. Account information, network identifiers, bridge/server values, client records and machine-specific settings are kept in the protected deployment documentation.

[Recorded verification summary](verification-summary.md) | [Installed program layout](installed-layout.md)
