# Where Project GHOST lives

[Return to the product overview](../README.md)

The documented installed layout separates the two public commands from shared logic, internal operations, protected configuration, runtime state and the manual. The paths below describe the v1.8 deployment documented on 4 December 2026.

## Installed system locations

| Location | Component role |
| --- | --- |
| `/usr/local/bin/ghost` | User command for profile selection, status and related program interfaces. |
| `/usr/local/bin/white` | User command for the WHITE GRAY workstation state and its controls. |
| `/usr/local/lib/ghost/` | Shared program library and shell integration. |
| `/usr/local/lib/ghost/libexec/` | Internal profile and helper operations called by the public commands. |
| `/etc/ghost/` | Protected Project GHOST configuration. |
| `/etc/tor/torrc.d/50-ghost.conf` | Tor integration configuration. |
| `/etc/NetworkManager/conf.d/99-ghost-passive.conf` | NetworkManager integration for profile-related network behaviour. |
| `/etc/sudoers.d/ghost-mode` | Scoped privilege policy for approved program operations. |
| `/var/lib/ghost/` | Protected active-profile state and saved settings needed for restoration. |
| `/usr/local/share/man/man1/ghost.1` | Local command manual, available with `man ghost`. |

## How the components work together

The user invokes `ghost` or `white`. The program uses its shared library and internal operations to apply the chosen profile, coordinate the relevant services and report the resulting state. Protected configuration supplies deployment-specific settings. Saved runtime state supports return to the normal workstation configuration.

## Documented program-source organisation

The installed program's source package is organised into the following component groups. These describe the program architecture; the public presentation repository supplies the overview, public guides and approved artwork.

| Program-source group | Purpose |
| --- | --- |
| `bin/` | The `ghost` and `white` command entry points. |
| `lib/` | Shared profile logic and shell-environment integration. |
| `libexec/` | Internal profile and helper operations. |
| `conf/` | Deployment configuration templates and service integration. |
| `man/` | Local manual source. |
| `tests/` | Program verification and profile-transition tests. |
| Installation, update and removal scripts | Controlled deployment, update and restoration operations. |

## Architecture upgrades and this map

The locations above describe the existing v1.8 installation. Gateway/workstation isolation and dedicated private bridges are committed upgrades whose final host roles, configuration locations and recovery procedures will be documented after implementation and validation. This map does not present an unbuilt gateway or private bridge as installed.

Only generic component roles belong in the public map. Bridge endpoints, VPN accounts, credentials, gateway addresses, operator identities and customer network details stay in the protected deployment documentation.

[Updated privacy architecture and verification requirements](privacy-architecture.md)

## Configuration and data handling

Only standard program paths and component roles are published here. Deployment configuration values, credentials, network/bridge/server identifiers, saved original settings, raw test output, engagement recordings and private backup inventories remain protected.

Use the documentation supplied with the actual workstation when administering its installation or maintenance. Operator-specific directories and browser profiles are intentionally omitted from this public map.

[Operating modes](operating-modes.md) | [Recorded verification summary](verification-summary.md)
