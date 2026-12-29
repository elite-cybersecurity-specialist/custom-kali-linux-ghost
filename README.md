![Project GHOST - ECS Custom Kali Linux: one system, four modes and single-command profile activation](assets/project-ghost-cover.png)

# ECS Custom Kali Linux - Project GHOST

<p align="center"><strong>FROM HOURS OF MANUAL SETUP TO A SINGLE COMMAND.</strong></p>

<p align="center"><strong>ONE SYSTEM. FOUR MODES.</strong></p>

**Coded for performance, anonymity, and security hardened.**

Elite Cybersecurity Specialist (ECS) brings workstation hardening, assessment workflows and profile automation together in **Project GHOST**. On an ECS-preconfigured Kali Linux workstation, log in, run the chosen command and let GHOST apply the prepared operating profile.

**No need to waste hours of time setting up before a pentest.** Required components and profiles are prepared during ECS provisioning; switching modes does not require installing the system again or manually repeating the setup before each assessment.

This repository presents the program, its four modes, documented installation layout and sanitised demonstrations. ECS arranges workstation provisioning, software delivery and support directly with the client.

[Four modes](#one-system-four-modes) | [What is automated](#what-project-ghost-automates) | [VPN and Tor](#vpn-providers-and-tor-privacy) | [Privacy architecture](docs/privacy-architecture.md) | [Screenshots](#program-screenshots) | [Installed layout](docs/installed-layout.md) | [Recorded results](docs/verification-summary.md) | [Price and contact](#package-and-contact)

## Start prepared. Run one command.

1. **Log in** to the ECS-preconfigured workstation on a working connection.
2. **Choose the profile** appropriate to the authorised work.
3. **Run its command.** GHOST coordinates the selected settings and reports status.
4. **Check readiness** and begin the assessment or privacy workflow.

Enter `ghost` to display the current profile and available choices. Use `ghost status` for the program's current status checks.

## One system. Four modes.

| Profile | Single command | Intended workflow | Recorded readiness |
| --- | --- | --- | --- |
| **WHITE GRAY** | `white gray` | Hardened everyday, whitebox and graybox workstation. | Approximately 20 seconds to return. |
| **GHOST BLACKBOX** | `ghost blackbox` | Authorised blackbox assessment with profile privacy settings and VPN connectivity. | Approximately 7 seconds. |
| **GHOST BLACKBOX TOR** | `ghost blackbox tor` | Selective Tor connectivity for chosen tools; other assessment traffic uses the VPN. | Approximately 60 seconds. |
| **GHOST TOR** | `ghost tor` | Tor-based privacy with fail-closed routing for the covered desktop user. | 26 seconds in the recorded final test. |

### WHITE GRAY

The normal hardened workstation for work that uses the operator's ordinary local identity. The documented configuration restores the hardware MAC and local time zone, uses normal tool User-Agents and retains shell history. Terminal recording is available through the profile's recording control. The VPN and underlying workstation hardening remain in place.

### GHOST BLACKBOX

Applies the Ghost assessment profile: session network-identity settings, UTC/locale settings, selected tool User-Agent handling and supported sensor-state controls. Assessment tools use the VPN path without Tor's protocol restrictions. New terminals use the profile environment and engagement recording behaviour.

### GHOST BLACKBOX TOR

Combines the Blackbox profile with Tor for explicitly selected applications and tools. This keeps a clear distinction between selected Tor connections and ordinary assessment traffic using the VPN. The agreed assessment scope determines which paths are appropriate.

### GHOST TOR

Provides transparent Tor routing for the covered desktop user's TCP and DNS traffic, with unsupported traffic blocked by the profile's enforcement rules. Root/system services remain outside that user-level Tor boundary and continue using their configured transport. Application compatibility follows Tor's supported protocols.

[Detailed operating-mode guide](docs/operating-modes.md)

## What Project GHOST automates

Preparing an assessment workstation involves multiple settings that must work together. Project GHOST coordinates the applicable controls for the selected mode:

- **Profile transitions:** entry, current-state reporting and return to WHITE GRAY.
- **VPN coordination:** connection hand-over and connectivity checks where a transition requires them.
- **Tor integration:** selected-tool routing or covered desktop-user routing, according to the mode.
- **Network identity:** profile-specific MAC, hostname and DHCP behaviour.
- **Browser and terminal environment:** relevant privacy settings, locale, time zone and shell behaviour.
- **Supported sensor controls:** microphone, webcam and Bluetooth state handling.
- **Status and verification:** checks that accompany the selected operating state.
- **Restoration:** return the supported settings to the recorded normal state.

The underlying ECS workstation configuration also covers selected operating-system, authentication, service-exposure, browser, network and audit controls. Required assessment tools, USB functionality and system maintenance remain part of the agreed setup and compatibility checks.

## VPN providers and Tor privacy

**Project GHOST uses NordVPN as its default tested VPN provider. Customers may use alternative compatible VPN providers, subject to integration and security validation.**

VPN-based assessment modes and Tor-based privacy workflows have separate routing requirements. The updated ECS delivery specification requires **direct Tor connectivity without an added VPN layer for Tor/.onion privacy access**. In the selective mode, any non-Tor assessment traffic remains a separately controlled VPN path. Route selection, DNS, IPv4/IPv6 handling and failure behaviour must be verified on the delivered configuration.

The recorded v1.8 desktop-user Tor boundary remains the baseline: covered user TCP/DNS traffic is handled by the profile, unsupported traffic is blocked, and root/system services are outside that user-level boundary. The direct-Tor delivery requirement and architectural upgrades require their own runtime validation; the historical profile results below are retained with their original scope.

### Integrated controls and delivery upgrades

| Control or capability | Status and delivery scope |
| --- | --- |
| NordVPN integration | Implemented; default tested VPN provider in the documented ECS baseline. |
| Tor integration and obfs4 bridge support | Implemented in the supplied ECS configuration. Bridge addresses, credentials and transport settings remain private. |
| Fail-closed network protection and DNS leak-prevention controls | Implemented for the configured profile boundary; applicable routing and failure checks form part of delivery validation. |
| Fingerprint-related profile controls | Implemented for the supported profile settings; application and browser behaviour are assessed separately. |
| Direct Tor route without an added VPN layer | Required in the updated Tor/.onion privacy delivery specification; revised routing awaits deployment validation. |
| Dedicated private bridges | Committed delivery upgrade; implementation and independent validation pending. |
| Gateway/workstation isolation | Committed architectural upgrade; implementation and independent validation pending. |
| Alternative VPN providers | Supported as an integration option, subject to compatibility and security validation for the selected provider. |

ECS first records a read-only baseline, then implements the agreed changes while preserving required hardening, tools and performance. Updated routing and isolation receive positive/negative, failure and recovery tests before their results are incorporated into the delivered handbook and assessment report.

[Privacy architecture, delivery requirements and verification](docs/privacy-architecture.md)

## Recorded verification results

| Recorded check | Result |
| --- | --- |
| Project hardening verification script | **37 OK / 0 FAIL** |
| Four operating profiles in the final test | **4 / 4 passed** |
| Reported VPN errors during the final test | **0** |

The current documented baseline is **v1.8**, with a recorded final Ethernet test on **4 December 2026**. These results describe that test and its scope. Readiness varies with the starting profile, hardware, network, VPN reconnection and Tor readiness. The hardening count refers to the project's verification script.

[Read the public verification summary](docs/verification-summary.md)

## Program screenshots

These are genuine, sanitised interface captures. They were taken on **3 December 2026** and retain the original terminal wording; the current instructions above follow the **4 December v1.8** configuration.

### Four operational modes

![Sanitised Project GHOST interface showing the four operating modes; local identity fields are concealed.](assets/screenshots/ECS_GHOST_01_Four_Modes.png)

### GHOST BLACKBOX activation

![Sanitised GHOST BLACKBOX activation showing automated configuration and status indicators; machine and network identifiers are concealed.](assets/screenshots/ECS_GHOST_02_Activation.png)

### Operational demonstration

![Sanitised Project GHOST operational demonstration with client targets and scan inventory concealed.](assets/screenshots/ECS_GHOST_03_Scan_Redacted.png)

## Where Project GHOST lives

The documented installation separates the user commands, shared program logic, internal operations, protected configuration and runtime state.

| Installed component | Purpose |
| --- | --- |
| `/usr/local/bin/ghost` and `/usr/local/bin/white` | The two user-facing commands. |
| `/usr/local/lib/ghost/` | Shared program logic and shell integration. |
| `/usr/local/lib/ghost/libexec/` | Internal operations invoked by the commands. |
| `/etc/ghost/` | Protected profile configuration. |
| `/var/lib/ghost/` | Protected runtime state while a profile is active. |
| `/usr/local/share/man/man1/ghost.1` | Local manual, accessed with `man ghost`. |

[Full installation map and component roles](docs/installed-layout.md)

## Full product poster

<details>
<summary>View the complete ECS Custom Kali Linux / Project GHOST poster</summary>

Original product artwork is retained. The written mode descriptions and delivery-status table define the traffic covered and the status of subsequent upgrades.

![ECS Custom Kali Linux Project GHOST poster, with the four modes and the single-command time-saving message.](assets/project-ghost-poster.webp)

</details>

## Package and contact

### 1250 USD

The ECS offer presents a **preconfigured and tested environment, Project GHOST automation, documentation and agreed support**. Contact ECS to confirm device compatibility, provisioning/delivery method, hardware requirements, third-party licence/account arrangements and the support scope for your engagement.

For authorised security assessments, professional workstation use and privacy research.

**Elite Cybersecurity Specialist (ECS)**  
**Yuhisern Navaratnam - Cybersecurity Engineer**  
**Malaysia | Business Registration: 202403184091 (MA0319303-P)**

- **Email:** [Yuhisern@protonmail.com](mailto:Yuhisern@protonmail.com)
- **WhatsApp:** [+60 17-279 1717](https://wa.me/60172791717)
- **Company profile:** [Elite Cybersecurity Specialist](https://github.com/elite-cybersecurity-specialist/company-profile)
- **Official website:** [ECS Cybersecurity Publications](https://elite-cybersecurity-specialist.blogspot.com/)
- **LinkedIn:** [Yuhisern Navaratnam](https://www.linkedin.com/in/yuhisern/) | [ECS company page](https://www.linkedin.com/company/elite-cybersecurity-specialist/)

[<img src="https://raw.githubusercontent.com/elite-cybersecurity-specialist/company-profile/main/assets/ecs-2026/source-images/contact/ecs-official-digital-name-card.png" alt="Original ECS digital name card for Yuhisern Navaratnam, Cybersecurity Engineer" width="525">](https://raw.githubusercontent.com/elite-cybersecurity-specialist/company-profile/main/assets/ecs-2026/source-images/contact/ecs-official-digital-name-card.png)

**Pentest . Remediate . Harden . Improvise**

