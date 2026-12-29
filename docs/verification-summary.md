# Project GHOST - public verification summary

[Return to the product overview](../README.md)

## Documented baseline

- **Program baseline:** Project GHOST v1.8.
- **Recorded final test:** 4 December 2026, Ethernet connection.
- **Environment:** ECS-preconfigured Kali Linux workstation.

This is a sanitised summary of the recorded project results. Deployment inventory, raw logs and private configuration are retained with the technical working records.

## Recorded outcomes

| Check | Reported result |
| --- | --- |
| Existing project hardening verification script | **37 OK / 0 FAIL** |
| WHITE GRAY | **Passed** |
| GHOST BLACKBOX | **Passed** |
| GHOST BLACKBOX TOR | **Passed** |
| GHOST TOR | **Passed** |
| Return/emergency-return test | **Passed in the recorded final run** |
| Reported VPN errors in that final run | **0** |

The final test record specifically reports zero post-quantum rekey timeout messages during the run. It records the selected profile transitions, observed connectivity, Tor checks where applicable and return to the normal workstation state.

## Source-reported readiness measurements

| Profile action | Recorded timing |
| --- | --- |
| Return to WHITE GRAY | Approximately 20 seconds. |
| GHOST BLACKBOX readiness | Approximately 7 seconds. |
| GHOST BLACKBOX TOR readiness | Approximately 60 seconds. |
| GHOST TOR readiness in the final test | 26 seconds. |

These measurements concern prepared-profile operation, including relevant connection checks. They are distinct from operating-system boot, workstation provisioning or installation. Starting state, hardware, network conditions, VPN reconnection and Tor readiness affect the elapsed time.

## What the checks describe

The hardening result refers to the project's existing 37-check script. The profile results refer to the documented configuration and recorded final run. Configuration, enforcement and relevant application behaviour are considered separately; an enabled setting and a functioning enforcement path have different roles.

The documented Tor enforcement boundary covers the desktop user, with supported TCP/DNS handling and blocking of unsupported traffic. Root/system services remain outside that user-level boundary.

The local operator uses the program's status interface and the delivered workstation guidance to check the current state. Future changes and deployments require their own applicable verification records.

## Subsequent changes and validation status

The **37 OK / 0 FAIL**, **4/4 profiles passed** and **zero reported VPN errors** above remain historical v1.8 results from 4 December 2026. They do not certify a later routing design, dedicated private bridges, gateway/workstation isolation or another VPN provider.

The updated delivery specification adds a direct Tor path without an added VPN layer for Tor/.onion privacy access. Dedicated private bridges and gateway/workstation isolation are committed implementation upgrades; the selected alternative VPN provider also requires integration validation. These changes need new records for their actual build and platform.

Verification records should identify the build/configuration, profile, test identity and privilege, network location, application, route, expected outcome, observed result and applicable logs. They should cover approved operation, denied bypass/fallback, DNS and IPv4/IPv6 paths, VPN/Tor loss, profile transitions, restart, update and restoration. Gateway isolation additionally requires testing the workstation's denied direct-egress path and its actual privilege boundary.

Record readiness again on the revised deployment. Acceptance includes required assessment tools, normal business/workstation functions, hardening persistence, performance and a tested rollback/recovery route. The delivered handbook and assessment report are updated to match those results.

[Privacy architecture, feature status and delivery requirements](privacy-architecture.md)

## Screenshot dates

The three public interface images were captured on 3 December 2026 and retain their original terminal wording. Current written instructions follow the 4 December v1.8 baseline. The earlier WHITE GRAY hardware-MAC option shown in the interface capture is superseded by the documented normal WHITE GRAY behaviour.

## Public-data boundary

The public repository contains selected result summaries and approved images. The complete workstation report, handbook, private account information, client evidence and backup/system images are retained privately.
