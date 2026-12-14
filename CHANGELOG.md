# Changelog

Customer-facing release notes for **AgenShield**. Each release's notes are also
attached to its [GitHub Release](https://github.com/agen-co/agenshield/releases),
alongside the signed installer and checksums.

Entries are grouped as **New** (features), **Improved** (enhancements), and
**Fixed** (bug fixes).

## Unreleased

## v2026.12.1 - 2026-12-14


### New

- **Cursor IDE Agent sessions can be captured on macOS.** When agent capture is enabled, AgenShield now records supported local Cursor IDE Agent prompts, tool requests and results, lifecycle events, and subagent activity with on-device redaction. The capture path is observe-only and separate from policy enforcement; Cursor CLI, hosted Cursor sessions, and Windows capture are unchanged.
- **Admin-initiated upgrades are more durable and controllable.** Signed upgrade orders now wait for a ready Mac, let the local user start or postpone when allowed, accept cancellation or replacement before installation starts, verify the installed version and extensions, and report readiness and results back to the cloud.

### Improved

- **Agent resource scans use less memory and read less unused data.** AgenShield now hashes large resource files in small chunks and avoids reading file bodies that are not needed for inventory or retry delivery, reducing startup scan memory spikes and avoiding unused file contents in retry queues.
- **Customer documentation now covers install progress and simplified app views.** Admins and users can find clearer guidance for device setup stages, user-action states, reduced dashboard modes, and hidden menubar behavior.

### Fixed

- **Large agent catalogs no longer block policy delivery.** When an agent profile grows beyond macOS enforcement limits, AgenShield now fits the profile consistently, preserves policy delivery, and retries failed bundle writes instead of treating them as complete.
- **Newer upgrade requests replace pending older ones.** If an admin sends a newer upgrade while an earlier update is still counting down, the device now switches to the newer request instead of refusing it and installing the older version.
- **Certificate trust prompts only appear when manual trust is needed.** MDM-managed Macs waiting for a device certificate now show a setup-in-progress state instead of offering a Trust Certificate action that cannot fix the issue.
- **Deleted agent resources no longer linger in the cloud catalog.** When workspaces, user-level resources, or denied resources are removed, AgenShield now reports the removal reason to the cloud and retries delivery, so admins see an accurate inventory instead of stale active entries.
- **Dashboard access is correctly refused inside agent sessions.** When AgenShield blocks a dashboard launch from inside an AI agent session, the app now receives the refusal reason and closes instead of retrying or opening a window.
- **Network inspection diagnostics are more precise.** AgenShield now matches each network flow to the proxy claim for that exact flow, so a different connection from the same agent no longer masks an uninspected one. Direct IP-address flows also include an explicit reason when they are left uninspected.

_macOS (Apple Silicon / arm64) is the supported platform for this release. Windows support is in alpha and not yet available for production use._



## v2026.12.0 - 2026-12-03

### New

- **macOS MDM deployment:** Added a unified deployment kit with silent installation and uninstall, automated cleanup, improved enrollment and re-enrollment, registration recovery, and Workspace ONE lifecycle safeguards.
- **Agent Keychain protection:** Added granular macOS Keychain access policies for AI agents and their process chains, with endpoint and host-agent enforcement, trusted caller verification, and dedicated telemetry.
- **Agent lifecycle monitoring:** Added observe-only monitoring of Claude Code and Codex CLI prompts, tool calls, results, permissions, and session events, with signed-policy controls and redacted telemetry.
- **CLI tool inventory:** Added discovery of CLI tools available to AI agents, with policy-controlled telemetry and no local alerts.
- **Policy distribution:** Added signed, CDN-based policy distribution for device cohorts with automatic fallback.

### Improved

- **Upgrade and network stability:** Reduced unnecessary network extension restarts, added automatic connectivity recovery, and improved upgrade progress reporting.
- **Security notifications and telemetry:** Improved alert clarity, file-copy context, binary signing attribution, and enforcement reporting while protecting sensitive data.
- **Daemon performance:** Reduced redundant policy broadcasts, optimized worker allocation, and moved blocking operations off the main execution path.
- **Agent attribution and enforcement:** Improved persistent agent attribution and process-chain policy evaluation.
- **Claude Code integration:** Improved certificate management through dedicated AgenShield-managed settings.
- **Dashboard experience:** Eliminated unnecessary dashboard launches and improved authorization handling.

### Fixed

- **Agent self-protection:** Hardened privileged commands, credentials, trusted binaries, native code loading, and critical processes against unauthorized access and manipulation.
- **Dynamic library injection:** Fixed environment-based injection detection and prevented sensitive values from appearing in logs.
- **Network inspection and memory management:** Closed network inspection gaps, improved connection handling, and resolved memory retention issues.
- **Policy enforcement:** Fixed emergency-disable race conditions, scoped process termination, and missing policy diagnostics.
- **Claude Code settings protection:** Preserved user-managed settings, ownership, and permissions during installation and uninstall.
- **Security status reporting:** Fixed inaccurate network filter and security extension status reporting in the CLI and Portal.

_macOS (Apple Silicon / arm64) is the supported platform for this release._



## v2026.11.2 - 2026-11-22


### New

- **Claude.ai connectors can now be approved under MCP lockdown.** AgenShield learns the vendor URL Claude Code uses for each claude.ai connector, so an approved connector can run under an approved-servers-only policy instead of being blocked because its checked URL was not known.
- **Admins can simplify the endpoint experience.** New **What matters** and **Status only** views let organizations show users only the protection status, required fixes, support, and blocked activity they need, while keeping protection and policy enforcement unchanged.
- **The macOS menu bar icon can stay out of the way when the device is healthy.** An admin can hide the AgenShield icon while no user action is needed; it returns automatically for sign-in, enrollment, permission, enforcement, or network-inspection issues, and background protection keeps running.

### Improved

- **Claude connector discovery is narrowly scoped.** AgenShield limits connector-list capture to Claude Code startup traffic, keeps normal model traffic out of inspection, and withholds connector URLs that look like they may contain secrets.
- **Background protection starts with a smaller memory footprint.** AgenShield no longer loads unused event-handling code into every background worker, reducing daemon startup memory while preserving the same protection coverage.
- **Important actions stay reachable in simplified views.** Pending agent-resource reviews, diagnostics, update prompts, sign-in, and support actions remain available even when admins choose a reduced endpoint view.

### Fixed

- **Claude Code org plugins stay allowed after sync updates.** When Claude Code refreshes an organization plugin to a new generation, AgenShield now recognizes the active plugin folder so approved plugin servers remain allowed instead of disappearing from the allowlist.
- **Telemetry and health reporting follow the right destination after restarts.** Devices with cloud-configured telemetry destinations now restore that routing before uploads resume, so post-restart events and health snapshots continue reaching the destinations configured by policy.

_macOS (Apple Silicon / arm64) is the supported platform for this release._



## v2026.11.1 - 2026-11-15


### New

- **Signed agent identity catalog for macOS:** AgenShield can now receive service-signed updates to known AI agent identities from AgenShield Cloud, so protections can recognize new vendor app builds without every tenant policy carrying the full identity list. The catalog is downloaded only when enabled by a verified signed policy.
- **Catalog health in device status:** Device status now reports whether the shared identity catalog is enabled, which environment it is bound to, and whether the latest catalog is fresh, pending, or applied.
- **Silent MDM install:** Admins can deploy AgenShield through MDM without opening the dashboard on first install. The menu bar app still starts in the background so protection can come up without interrupting the user.

### Improved

- **Agent identity updates are safer to roll out:** macOS verifies the catalog's signature, environment, channel, generation, and expiry before using it, and keeps the last verified catalog active during CDN or network outages.
- **Policy application is tied to the current installation:** Catalog and policy writes are fenced to the enrollment that started them, preventing a re-enrollment from applying policy data that belonged to the previous installation.
- **Agent app detection is more precise:** AgenShield can identify supported agent apps from declared install locations, native hashes, package metadata, and version files without launching the apps, and treats uncertain probes as unknown instead of silently dropping related evidence.
- **Catalog downloads recover better after restart:** Devices remember the cloud-provided CDN location so catalog polling can resume after a daemon restart before the next successful cloud sync, and validation prevents cached download metadata from being reused for the wrong origin.
- **MDM install reporting is more accurate:** The MDM deployment instructions now use a download-first script so a failed installer download is reported as a failed MDM job instead of a successful run that installed nothing.
- **Unattended MDM uninstall is clearer:** Admins can run the campaign uninstall flow with no user at the Mac, with documented exit codes that distinguish completed removal, removal waiting for profile removal or restart, and unfinished cleanup.

### Fixed

- **Agent catalog updates finish cleanly on healthy Macs:** The catalog no longer stays pending with repeated retries after macOS protections have already accepted the policy. If confirmation times out, diagnostics now identify which condition blocked it.
- **Stale catalogs no longer block policy updates:** If a catalog expires while the device is offline or the CDN is unavailable, AgenShield keeps using the last verified catalog instead of failing subsequent policy writes.
- **Native policy receipts are stricter on macOS:** AgenShield now waits for the Endpoint Security extension, content filter, and transparent proxy to confirm the exact policy bytes before marking catalog-backed policy changes as applied.
- **Transparent proxy readiness is no longer confused by restarts:** Proxy liveness and policy-receipt heartbeats are bound to the current proxy start attempt, avoiding stale acknowledgements after a provider restart.
- **Connection drops from other network filters are detected and mitigated:** When another vendor's macOS network filter repeatedly restarts and interrupts open connections, AgenShield now warns in the desktop app, menubar, and `agenshield doctor`, temporarily pauses its own filter when safe, and restores protection after the other filter has been quiet.
- **Profile-owned proxy rows are reported clearly:** During emergency stand-down, AgenShield now recognizes when an MDM profile owns the transparent proxy row, stops retrying an impossible disable, and exposes the condition in status and diagnostics.
- **Catalog status failures are clearer:** If local catalog health cannot be loaded, AgenShield now reports and logs that failure instead of making catalog updates look like they are simply not running.
- **Approved Claude Code MCP packages can be added normally:** `claude mcp add` no longer rejects approved npm or PyPI MCP packages before they appear in a local config. Admin-managed-only mode still admits only the servers administrators manage.
- **Claude Code MCP blocks are more precise:** A catalog block now blocks only the matching MCP launch instead of every server that shares the same name, while blocked organization plugin launches and blocked expanded commands or endpoints still stay out of Claude Code's managed allowlist.
- **First-install certificate trust is reliable on managed Macs:** New MDM installs switch to the trusted device certificate in seconds instead of waiting for the next polling cycle, and apps that were already running during first install receive certificates from the trusted authority rather than the interim one.
- **The dashboard connects correctly after Intune installs:** The dashboard no longer inherits the wrong home directory from an MDM-launched install, which could leave it stuck on "Connecting…" even while the daemon and extensions were healthy.
- **Dashboard diagnostics explain connection failures better:** When the dashboard cannot reach the daemon, its own logs now record what failed and fallback diagnostics include those dashboard logs so support can identify the cause.
- **Security hardening:** Catalog data with an invalid environment, excessive validity window, unsafe generation rollback, malformed content, or untrusted local storage is rejected before it can affect enforcement.


_macOS (Apple Silicon / arm64) is the supported platform for this release. Windows support is in alpha and not yet available for production use._



## v2026.11.0 - 2026-11-10


### New

- **Agent settings review now shows workspace and branch context.** AgenShield reports sanitized agent settings per workspace and branch, including Claude Code MCP servers, trust flags, local workspace settings, and installed agent version, so admins can review agent configuration in context.
- **Native MCP lockdown now covers more AI apps.** Admins can use one lockdown switch to enforce approved-only or managed-only MCP servers across Claude Code, GitHub Copilot, Codex, and Claude Desktop, with required gateways and AgenShield-managed MCP access handled automatically where supported.

### Improved

- **Settings inventory uses less endpoint work at scale.** AgenShield skips unchanged settings files, avoids repeating redaction work, refreshes Git context only when needed, and periodically resends unchanged settings so large workspaces stay responsive.
- **Desktop diagnostics now preserve tray activity.** The AgenShield desktop app keeps a bounded, redacted tray log with startup, quit, connectivity, and error events, giving support better context when investigating dashboard or menubar issues.
- **Diagnostics bundles handle large and unusual logs more safely.** Oversized text logs are clipped only at redaction-safe record boundaries, ambiguous text encodings are withheld instead of guessed, and collection failures are recorded as warnings rather than crashing the diagnostics download.
- **Policy guidance clarifies inherited access for agent-launched tools.** The public policy docs now explain that shells, scripts, package managers, and other programs started by an agent inherit that agent's restrictions, and how admins can make targeted exceptions without weakening the agent's overall policy.
- **Troubleshooting guidance more accurately explains Claude Code pauses.** The public troubleshooting page now distinguishes AgenShield tool-call delays from Claude Code's Reduce motion display behavior, so admins can avoid mistaking a quiet timer for intercepted model traffic.
- **MCP approvals are matched more precisely.** Where the agent supports it, AgenShield now locks MCP access by exact command, URL, or plugin identity instead of relying only on server names, so renamed local servers and unapproved plugin servers cannot inherit trust.
- **Managed MCP settings are safer to apply and withdraw.** AgenShield updates only the MCP settings it owns, preserves administrator or MDM-managed values, removes stale managed MCP entries on uninstall, and avoids creating root-owned config folders for apps that are not installed.
- **MCP catalog entries now explain why a device allows a server.** Settings and plugin detections report the same allow or refuse decision that AgenShield enforces locally, so the dashboard no longer labels organization-distributed Claude plugin servers as refused when the endpoint actually allows them.

### Fixed

- **Security hardening: credentials stay out of settings reports.** Health checks and settings snapshots now sanitize tokens, headers, authorization values, environment secrets, URL credentials, secret command flags, and permission-rule command text before settings data leaves the device while preserving non-secret signals needed for review.
- **Security hardening: diagnostics redaction is stricter around truncated logs.** Diagnostics bundles no longer risk exposing credentials when a size limit cuts through an authorization header, wrapped secret, PEM key, or mixed-encoding installer log; unsafe tails are withheld and called out in the bundle manifest.
- **Uninstall removes AgenShield-managed agent settings.** Uninstall now asks AgenShield to withdraw settings it previously wrote, helping prevent stale company announcements or managed Claude Code settings from lingering after removal while preserving user- or MDM-owned values.
- **Network protection recovery is clearer and more reliable.** AgenShield now restarts a stuck transparent proxy when it can, has `activate` and `doctor --fix` try to restart an approved but stopped network extension, and reports when macOS requires a full restart instead of claiming protection is active.
- **Security hardening: MCP lockdown closes agent-specific bypasses.** Copilot no longer discards a managed allowlist because of an invalid server name, Codex plugin servers are filtered under lockdown, and Claude Code policy stays locked through version lookups, restarts, and unreadable plugin files.
- **MCP gateway and Codex cleanup are more reliable.** Claude Code now receives usable remote gateway entries, Claude Desktop no longer gets gateways it cannot run, and removed Codex servers no longer leave behind configuration fragments that can make Codex reject its config.
- **MDM-managed Macs keep AgenShield protections harder to disable.** On macOS 15 and later, the MDM profile now prevents users from turning off or removing the AgenShield Endpoint Security and Network extensions in System Settings or Finder, while still allowing approved uninstall and offboarding workflows.

### Windows (alpha — coming soon)

Windows support is in **alpha** and not yet available for production use. It is not installed or enabled by the macOS release; the items below track progress toward general availability.

- **Windows process tracking no longer depends on a macOS-only attribution file.** The alpha daemon now starts the Windows liveness recovery path directly, eliminating misleading startup warnings and cleaning up process-view entries when a driver exit event is missed while preserving a grace period for late file activity.
- **Audit-mode network checks no longer block off-envelope traffic.** The alpha Windows driver now observes and reports traffic outside a governed agent's assigned destinations in audit mode instead of denying it, while explicit network blocks and enforcing policies still block as expected.
- **Endpoint-security interference is handled with fewer repeated PowerShell starts.** When endpoint security repeatedly kills or prevents Windows PowerShell probes, the alpha service backs off, pauses affected process scans or host probes, reports the condition in status and diagnostics, limits command-line reads to processes policy can act on, and documents narrow EDR exclusions for admins.
- **Governed Windows agents are contained even without a network allowlist.** In enforce mode, an agent with no authored network allow can still reach its own signed profile hosts, but general internet access stays blocked; removing the last allowlist no longer reopens every destination.
- **"Allow only these hosts" preserves each agent's required service access.** A broad allowlist baseline no longer cuts an identified agent off from the API hosts in its signed profile, while explicit host blocks still take precedence and profile-host support is reported in policy health.
- **Windows command, host-policy, and installer-upgrade fixes passed signed laptop validation.** The alpha Windows build now has physical-laptop evidence that the allowlist behavior, Bash-to-PowerShell deny coverage, and installer-permission fix work across an in-place upgrade and reboot on a signed beta install.
- **Windows installs tolerate non-default system-folder permissions.** The Windows installer now verifies AgenShield-owned folders instead of rejecting a PC because a Windows system folder has broad inherited permissions, preventing affected installs from rolling back with installer error 1603 while keeping AgenShield product folders protected.
- **Windows diagnostics bundles collect native troubleshooting evidence.** The alpha build can gather service and installation logs, driver health and traces, relevant Windows Event Log records, certificate trust state, network and performance snapshots, tray logs, and crash metadata while leaving kernel dump memory out of the bundle.
- **Windows diagnostics preserve network evidence and judge the Windows driver directly.** Alpha diagnostics now prioritize network configuration and Windows Filtering Platform details before slower event-history collection, report probe timing, and evaluate the Windows kernel driver's live enforcement state instead of showing irrelevant macOS extension warnings.
- **Windows diagnostics passed attested beta validation.** The alpha beta build was verified through upgrade, rollback, reboot, uninstall, reinstall, and authenticated diagnostics checks with a Microsoft-attested driver; remaining gaps are recorded for tray-log archive coverage, display-version reporting, and production-posture validation.
- **Windows component logs are more durable and support-friendly.** Service-host, network-filter, broker, driver-operation, tray, and kernel diagnostic logs now rotate with bounded retention, and driver health includes latency measurements that help diagnose enforcement slowdowns without changing enforcement behavior.
- **Windows diagnostic collection reports gaps instead of hiding them.** Missing files, unavailable event channels, permission failures, collection timeouts, and skipped oversized or unsafe artifacts are listed in the bundle manifest so support can distinguish "nothing happened" from "evidence could not be collected."
- **Windows uninstall now removes AgenShield instead of stopping at a sudo error.** From an elevated Administrator terminal, the alpha CLI signs the device out, restores agent CLIs, removes the app, background service, security driver, leftover folders, and AgenShield-created local accounts, then reports anything still present; non-elevated runs stop without changing the system.
- **Full Windows uninstall now cleans up AgenShield's local CA trust.** The alpha uninstall removes AgenShield's own trusted CA root and private key after product removal, preserves customer-owned campaign roots or unproven certificates, and reports when admin follow-up is needed.

_macOS (Apple Silicon / arm64) is the supported platform for this release. Windows support is in alpha and not yet available for production use._



## v2026.10.4 - 2026-10-30


### Fixed

- **Agents keep working through inspection certificate changes.** Long-running agents that started before a certificate rotation now continue to use the previous trusted certificate for a grace period, so inspected connections do not fail just because the agent has not restarted yet.
- **Restart prompts are more precise.** When an agent genuinely needs a restart after a certificate change, AgenShield identifies the affected agent in the app instead of treating the destination host as unsafe and bypassing inspection for other traffic.
- **The transparent proxy recovers after profile updates.** If an MDM profile replacement drops the proxy session, AgenShield now restarts it automatically without prompting the user.
- **Admin health reporting catches proxy outages.** Devices now report when the transparent proxy remains down, so the portal can show affected Macs instead of appearing healthy while inspection is unavailable.
- **Pre-release upgrades choose the newest build correctly.** The macOS bootstrap installer now compares alpha, beta, and release-candidate builds by build stamp when they share the same release version, so a newer beta is not skipped or replaced by an older release candidate during managed testing.

_macOS (Apple Silicon / arm64) is the supported platform for this release. Windows support is in alpha and not yet available for production use._



## v2026.10.3 - 2026-10-29


New

* Zero-touch user assignment for MM-enrolled Macs. AgenShield automatically links devices to users defined in the MDM profile, without requiring login, and preserves assignments during temporary cloud failures.
* Per-device inspection CAs. Managed Macs can use device-specific intermediate CAs chained to the campaign root, with keys secured in Keychain and safe, deferred issuance.

Improved

* Network health monitoring. Device health now tracks IPv4 and IPv6 reachability, helping identify broken connectivity.
* Better responsiveness under load. Dashboard, alerts, activity, agent views, and Claude Code tools remain responsive during heavy system activity.
* More efficient TLS inspection. Improved handling of large headers, connection closures, logging overhead, and rejected cloud uploads.
* Safer inspection CA rotation. Root changes require signature, trust, and MDM pin validation, while failed issuance or locked devices retain their existing CA.
* Enhanced network diagnostics. Diagnostic bundles now capture network-extension timings, DNS, proxy and network state, plus recent Wi-Fi events for easier troubleshooting.
* More complete proxy troubleshooting. Diagnostic bundles now include recent content-filter drops from other apps and longer network logs, making it easier to investigate proxy-related connectivity issues after sleep or filter restarts.

Fixed

* Authentication & enrollment. Improved session recovery after sleep, preventing unnecessary sign-outs and credential loss. Fixed stale enrollment status, delayed login screens, and unnecessary System Settings prompts during MDM-approved installations.
* Network & connection recovery. Fixed IPv6 fallback failures, hanging MCP calls, stale HTTP/2 connections, and connectivity issues after sleep or unattended content-filter restarts.
* TLS inspection & certificates. Fixed compatibility with macOS’s built-in git and curl, certificate issuance while locked, and certificate persistence across restarts. Device CA policy changes now reliably trigger issuance. Existing roots may require a one-time trust approval.
* Claude Code & managed settings. Improved compatibility with claude.ai-managed configurations, accurate reporting of applied controls, and safe cleanup of removed policies without overwriting developer-owned settings or crossing account boundaries.
* Managed settings reporting. Shielded agent settings failures stay visible in the portal until the affected agent recovers or the control is no longer enforced, so successful updates elsewhere on the device no longer mask a remaining failure.
* Agent activity & policy enforcement. Fixed merged activity records and incorrect timestamps, preserving distinct commands and enforcement details. Agent-specific command exceptions remain narrowly scoped, with unsupported argument-specific exceptions rejected.
* Security & emergency controls. Strengthened local endpoint authentication, updated vulnerable Node2Shell runtimes, and added Electron HTTP-response protections. Emergency disable now persists through recovery until explicitly cleared, with safer command retries.
* Installation and first-run enforcement. Fresh MDM installs now confirm AgenShield health on stock fleet Macs, clear fail-open mode faster once healthy, and correctly attach a sign-in started from the AgenShield window during installation.
* Certificate rotation continuity. Macs now switch to a new device or tenant root only after macOS trusts it, unmanaged Macs can complete verified root rotations, running agent sessions keep trusting the proxy through staged rotations, and failed Trust Certificate actions explain what went wrong.
* MDM-delivered certificate roots. Macs whose MDM profile already installs the AgenShield root now use a device certificate under that trusted root during upgrades, avoiding unnecessary administrator trust prompts even when the tenant has not switched certificate policy yet.
* More accurate upgrade events. Brief content-filter and proxy handoff gaps during upgrades are no longer reported as divert evasions, reducing false enforcement noise while preserving required blocking behavior.
* MDM profile updates no longer disable protection. Editing or reapplying an MDM profile can no longer leave AgenShield’s network extension off; AgenShield detects the macOS teardown and reactivates protection instead of treating it as a restart-required or user-disabled state.


_macOS (Apple Silicon / arm64) is the supported platform for this release. Windows support is in alpha and not yet available for production use._



## v2026.10.2 - 2026-10-18


### New

- **Skill approval requests.** Admins can now request and track individual skill approvals directly from the dashboard.
- **Claude Code mod protection.** AgenShield now detects mods, reviews their capabilities, and requires explicit approval before use.
- **Improved device enrollment.** Admin enrollment tokens now take priority over MDM profiles, enabling safer device re-enrollment and tenant switching.

### Improved

- **Security hardening:** Updated third-party components used by the desktop app, background service, MCP integrations, web server, parsers, and networking stack to patched versions, reducing exposure to known dependency vulnerabilities.
- **Packaged dashboard reliability:** Added release-time checks that prevent AgenShield from shipping a desktop dashboard that would launch with missing packaged dependencies, helping keep tray, dashboard, and diagnostics features available after installation.
- **Better MCP management.** More accurate server detection, safer approvals, improved configuration handling, and more reliable connections.
- **Clearer scan reports.** More detailed results and warnings simplify troubleshooting.
- **More reliable monitoring.** Improved automatic recovery for resource monitoring, MCP connections, and agent sessions.
- **Better MDM enrollment recovery.** Clearer errors and recovery guidance when enrollment or management profiles fail.
- **Lower resource usage.** Reduced disk writes, excessive logging, and background processing during heavy agent activity.
- **More reliable upgrades.** Better recovery after sleep, automatic post-upgrade refresh, and improved update retries.
- **Clearer secret-exposure alerts.** Admins receive safer details about redacted credentials and their destinations when identifiable.
- **Smarter resource scanning.** Faster skill inventory scans and fewer repeated uploads for missing files.
- **Clearer update status.** Users now receive a single notification before and after AgenShield updates, including cloud-forced updates, so brief network interruptions during extension replacement are easier to understand.

### Fixed

- **MCP security and stability.** Strengthened access controls, policy enforcement, approval handling, connection reliability, and inventory cleanup.
- **Skill, mod, and workspace security.** Strengthened approval validation, credential protection, policy enforcement, and safe workspace cleanup and recovery.
- **Secret redaction.** Credentials in skills, plugins, and instruction files are now redacted before upload.
- **Enrollment and authentication security.** Fixed tenant-switching issues, incorrect profile selection, stale authentication responses, and sensitive token exposure.
- **Sign-in stability.** Temporary connection issues no longer trigger unnecessary sign-ins.
- **System extension status.** Fixed incorrect protection states caused by stale extension records, with clearer restart guidance.
- **Network protection and reliability.** Fixed enforcement continuing while paused, intermittent HTTP 502 errors, and delayed emergency-disable status updates.
- **Large plugin uploads.** Increased upload limits for Claude Code plugins.
- **Cleaner uninstall recovery.** Uninstall now clears AgenShield certificate settings from the user's session and preserves a usable certificate bundle for already-open terminals and IDEs, so tools like curl and git keep working after removal.

### Windows (alpha — coming soon)

Windows support is in **alpha** and not yet available for production use. It is not installed or enabled by the macOS release; the items below track progress toward general availability.

- **Windows tray packaging is more reliable:** Alpha Windows builds now run the same packaged-dashboard dependency checks before staging the tray app, so a tray that would fail to launch is caught during packaging instead of being silently included.
- **Windows recovery evidence is validated more carefully.** Alpha Windows recovery checks now re-read and verify source contents before trusting cached evidence, reducing the chance that a rapid same-size file rewrite is missed.

_macOS (Apple Silicon / arm64) is the supported platform for this release. Windows support is in alpha and not yet available for production use._



## v2026.10.0 - 2026-10-06

### New

- **Agent hooks for Cursor and Codex.** AgenShield can now enforce policy checks for additional AI coding agents before actions are executed.
- **AgenShield MCP support.** Compatible agents can now check policy, view status and denials, and request approvals through AgenShield MCP.

### Improved

- **Stronger local security.** Improved local service communication, credential protection, log redaction, and policy-update validation.
- **Clearer protection status.** The app and CLI now provide more accurate starting, degraded, and recovery states.
- **Lower CPU and event volume.** Reduced unnecessary polling, background processes, scans, and duplicate telemetry.
- **More accurate MCP behavior.** MCP requests are now linked to the correct agent session for better status, policy, denial, and approval handling.
- **Better MDM deployment support.** Improved headless installation, deployment validation, extension approval detection, and macOS compatibility checks.
- **Better resource verification.** Resource discovery, ordering, uploads, and git provenance are now more consistent.
- **More reliable extension validation.** Release packages now verify macOS extension permissions before deployment.

### Fixed

- **More reliable upgrades and recovery.** Network-filter transitions, busy installations, startup recovery, and extension activation checks now recover more consistently and provide clearer guidance when action is required.
- **Device state is now more accurate.** Sign-in status, disk health, extension state, and cloud-managed configuration now better reflect the device's actual condition.
- **Upgrades preserve device configuration.** Package updates no longer reset enrollment, local history, agent catalogs, MCP posture data, or other cloud-managed settings.
- **Safer agent file handling.** Legitimate atomic file writes, including Claude Code session updates, no longer trigger unnecessary enforcement.
- **MCP behavior is more consistent.** Approval polling, read-only calls, dry runs, and internal AgenShield MCP reporting now behave correctly without unnecessary denials or activity.
- **Agent discovery is cleaner.** AgenShield reports installed agents and newly created workspace skills without attempting to install agents automatically.
- **MDM and system-extension handling is more reliable.** Newly applied profiles and Macs with large extension histories are detected correctly without stale or missing-extension states.

_macOS (Apple Silicon / arm64) is the supported platform for this release. Windows support is in alpha and not yet available for production use._



## v2026.9.1 - 2026-09-17


## What's New

* **Console-managed updates** — Admins can remotely stage and control fleet updates, including interactive prompts, postponements, and update status tracking.
* **Endpoint health reporting** — `agenshield doctor --report` now provides a complete view of enrollment, control-plane, MDM, profile, and setup health.
* **Settings diagnostics** — Compare console-defined agent settings with the configuration actually applied on the Mac.
* **MCP server pre-approval** — Admins can approve MCP servers before they are first used, including local command-based servers.
* **In-app enrollment recovery** — Installed but unenrolled Macs can now complete registration directly from the dashboard or menu bar using an admin-provided token.

## Improvements

* **Faster and more reliable cloud commands** — Update, pause, and emergency commands now use the existing device heartbeat channel with delivery tracking, retries, and safer fleet-wide backoff.
* **Better MDM deployment behavior** — Managed enrollment profiles are treated as bootstrap configuration and no longer unexpectedly move enrolled Macs between control planes.
* **Cleaner approval flows** — System Settings opens only when macOS actually requires user approval, reducing unnecessary prompts on MDM-managed Macs.
* **Improved extension health monitoring** — Health checks are more resilient on busy Macs and reduce false degraded-state alerts.
* **Better diagnostics and troubleshooting** — Enrollment, certificates, MDM state, agent settings, remote commands, and extension failures now provide more specific causes and recovery guidance.
* **Lower logging and disk overhead** — Policy updates log compact summaries and resource usage writes are batched.
* **More consistent console data** — Device and MCP tables now sort before pagination, keeping displayed rows, ordering, and counts aligned.
* **Clearer enrollment state** — The dashboard, menu bar, CLI, and diagnostics now distinguish removed, never-enrolled, local-mode, and partially enrolled devices.

## Fixes

### Enrollment & Updates

* Fixed managed upgrades unexpectedly changing a device's control plane or enrollment identity.
* Failed enrollment is no longer recorded as successfully completed.
* Enrollment now preserves specific DNS, network, firewall, certificate, and TLS failures for diagnostics.
* Enrollment correctly respects system-trusted certificates on managed networks.
* Re-enrolled Macs now recover the signing keys required for remote console commands.
* Interactive update retries preserve the requested version and no longer rerun already-completed updates.
* Remote command receipts and results survive daemon replacement during upgrades and prevent duplicate privileged operations.

### macOS & MDM

* Fixed duplicate content-filter entries on MDM-managed Macs, including more complex disabled-profile and multi-filter states.
* Uninstall now removes AgenShield-owned filters without deleting MDM-owned configuration.
* System-extension approval detection now uses structured profile information for more accurate MDM state reporting.
* Macs that lose security extensions after a macOS upgrade can automatically recover when managed policy permits it.
* Installer activation now correctly distinguishes user approval requirements from MDM policy blocks.
* Emergency pause waits for proxy configuration changes to finish and clearly reports when an MDM-owned profile must be changed by IT.

### Certificates & Connectivity

* Missing or untrusted inspection certificates no longer break AI agents, MCP servers, or command-line tools; encrypted inspection safely falls back instead.
* Certificate repair now handles MDM trust, timeouts, retries, and menu-bar recovery more reliably.
* Shielded agents now receive the correct trusted certificate bundle for tools such as Python, Git, and Cargo.

### MCP Enforcement

* Fixed Codex MCP discovery so AgenShield reads the configuration Codex actually uses.
* Removing an MCP server from the approved list now also removes stale managed allowlist entries.
* Remote MCP allowlists now use consistent host matching, including IPv6 and non-default ports.
* Temporary package metadata lookup failures no longer cause MCP enforcement to be skipped.

### Policy & Monitoring

* Network rules that cannot be enforced because required app scope is missing are now reported as inactive instead of active.
* Monitor-mode events retain rule, severity, decision-layer, and notification details for accurate console review.
* File-activity monitoring failures now correctly mark endpoint health as degraded.
* Deny notifications no longer write directly into agent terminal UIs.
* User-level agent settings created by AgenShield are properly removed when an admin disables the corresponding control.

### Console & User Experience

* Revoked devices are hidden from default console views and related counts now match displayed devices.
* Signed-in users remain correctly associated with their devices after stale cloud-session claims are repaired.
* Unenrolled Macs no longer show login actions that cannot succeed and instead display the appropriate enrollment recovery flow.
* The macOS dashboard icon now follows Apple's standard icon sizing.

### Security

* Hardened the local setup-retry flow to accept only native local callers and ignore caller-provided enrollment destinations.
* Diagnostics and enrollment artifact handling were hardened to prevent token exposure.


_macOS (Apple Silicon / arm64) is the supported platform for this release. Windows support is in alpha and not yet available for production use._



## v2026.9.0 - 2026-09-02


### New

- **Clearer “why flagged” context for JWT findings.** Secret-detection events now preserve the claim-check outcome and decoded hostnames needed to understand why a JWT was treated as unbound, without sending the token itself.
- **Health and performance diagnostics carry cause details.** Shield-degraded events now keep their reason, and daemon stall diagnostics include memory and garbage-collection attribution so admins and support can triage endpoint load more precisely.
- **Fleet-wide setup status for unfinished installs.** The Frontegg Portal can now show which devices still need setup steps such as extension approval, Full Disk Access, duplicate filter cleanup, or certificate trust, including status chips, setup filters, and per-device detail.

### Improved

- **Managed deployments recover network inspection after unlock.** When an MDM install lands on a locked Mac, AgenShield now recognizes the locked keybag condition and retries certificate setup as soon as the user unlocks the device instead of waiting for a long backoff timer.
- **MDM script installs fail fast on incorrect privilege settings.** Non-interactive macOS installs now check for root before downloading the package and tell Intune admins to run the script as root when that setting is wrong.
- **Dashboard connectivity is more resilient.** The dashboard now keeps its event stream active through sign-in, retries silent or stuck connections, refreshes after daemon restarts, and updates stale version information after upgrades.
- **Lower daemon overhead on macOS.** AgenShield now caches repeated device probes, avoids duplicate system profile reads, bounds process reconciliation work, and increases the daemon worker pool used by managed installs and upgrades.
- **Telemetry suppression is more consistent.** Suppression rules now apply to additional security, network, MCP, and enforcement event streams that previously bypassed the shared filtering path.
- **Unfinished setup signals are more reliable for admins.** Setup issues are now reported using the same logic as the desktop app, send both problem and recovery updates, and stay present in health reports even when telemetry is trimmed.
- **Certificate trust repair is quieter after unattended installs.** AgenShield now retries silent certificate-trust repair at boot and after unlock without showing surprise password prompts, while keeping the menu bar action available when administrator approval is still required.

### Fixed

- **Duplicate content-filter cleanup no longer reports false success.** If a duplicate filter entry is owned by an MDM profile and AgenShield cannot remove it, the installer and dashboard now explain that an admin or MDM must remove it while confirming filtering remains active.
- **Fewer spurious “Shield degraded” alerts under load.** Concurrent status checks now share a single extension-health decision, so a burst of timed-out probes no longer spends the degradation tolerance all at once while enforcement is still running.
- **Network-inspection setup failures are explained correctly.** Menubar and diagnostic messages now distinguish a locked keybag from a daemon problem, making post-install remediation clearer for managed Macs.
- **Certificate trust state stays consistent after zero-touch installs.** The certificate file is now resolved through the signed-in user’s home directory instead of the root daemon’s environment, so the menu bar “Trust Certificate” action and HTTPS inspection status reflect the same device state.
- **Setup prompts no longer disappear while platform details load.** The “Finish protecting this device” panel now updates when the host platform is known, so a half-installed Mac is not left without either the panel or the menu bar banner.
- **Duplicate network-filter status is consistent across the app and console.** A Mac with duplicate content-filter entries now reports the same diagnosis locally and in fleet health, avoiding one surface saying healthy while another says action is needed.
- **Security hardening:** Certificate-trust cleanup now retries restoration of temporary privilege changes, and troubleshooting guidance no longer recommends manually trusting a copied certificate file.

_macOS (Apple Silicon / arm64) is the supported platform for this release. Windows support is in alpha and not yet available for production use._



## v2026.8.5 - 2026-08-31


### New

- **Token-free MDM profile option:** Admins can now use a deployment profile that carries macOS approvals and cloud settings without embedding the campaign enrollment token in the profile stored on devices.
- **More controlled scripted installs:** Scripted and MDM installs can explicitly target the intended local user account, making unattended deployments safer on shared, headless, or root-run Macs.

### Improved

- **Faster enforcement on busy Macs:** Agent ancestry checks now reuse cached results on the macOS authorization hot path, reducing repeated process lookups under large policy bundles and high agent activity.
- **Smoother installs and upgrades:** Process discovery, fallback enforcement workers, shield-mode probes, and policy-apply handling now avoid several main-thread stall loops that could make a Mac feel slow immediately after install or upgrade.
- **Clearer MDM rollout guidance:** The deployment docs now present one recommended MDM path, explain when to use the all-in-one profile, and add troubleshooting for installs that complete but do not enroll.

### Fixed

- **MDM script-runner enrollment no longer reports false success.** Root-run installs now stage enrollment for the account AgenShield actually uses, report the checked locations when no token is found, and fail unattended runs when enrollment or service startup did not complete.
- **Certificate trust recovery is more reliable.** AgenShield now retries stalled CA preload work, always processes a successful late CA load, avoids races between trust checks, and no longer leaves traffic inspection disabled when a CA is already available.
- **Policy sync recovers from slow bundle applies.** A policy bundle that outlives the apply watchdog no longer wedges future polling until a long forced refresh; AgenShield bounds the wait and resumes delivery correctly.
- **Security hardening:** Install and postinstall paths now reject unsafe symlinked hand-off locations, avoid root writes through user-controlled paths, verify trusted enrollment-token ownership, and clean up consumed enrollment tokens instead of leaving stale credentials behind.
- **Correct user targeting across root-run workflows.** CLI, keychain, managed-preference, MCP profile scanning, and install paths now share one account-resolution flow, reducing cases where state was written to one user's home and read from another.
- **Managed enrollment names are normalized.** Organization names read from managed preferences are trimmed consistently, preventing the same tenant from appearing under slightly different names across enrollment channels.
- **Managed settings are withdrawn cleanly.** When an admin removes the last managed agent setting, devices can receive an explicit empty settings roster instead of leaving previously written settings behind.

_macOS (Apple Silicon / arm64) is the supported platform for this release. Windows support is in alpha and not yet available for production use._



## v2026.8.4 - 2026-08-27


### New

- **Removed devices recover in place.** When an administrator removes a Mac from the organization, AgenShield now stands down safely, shows a clear removed-device state in the dashboard and menubar, and lets the user re-enroll with a fresh enrollment token after the current policy is applied — no uninstall or reinstall required.

### Improved

- **MDM deployment is easier to validate.** Fresh configuration profiles are more compatible with Workspace ONE, and the deployment docs now include Workspace ONE steps, clearer profile checks, macOS requirements, and safer troubleshooting commands that avoid exposing enrollment tokens.
- **Fleet views handle removed devices more cleanly.** Removed-device records are retained for audit and recovery, but no longer clutter the normal device list by default.
- **Status reports are more useful under load.** `agenshield status` and `agenshield doctor` now report worker health correctly, preserve partial health details when the local service is busy, and explain high-load timeouts instead of suggesting the service is simply broken.
- **Troubleshooting coverage expanded.** New public guidance explains removed-device recovery, MDM profile installation failures, and agent helper blocks caused by policy scope.
- **Troubleshooting now covers missing sign-in links.** New public guidance explains what it means when the menubar cannot return a sign-in link, how to confirm the Mac is not enrolled, and how an administrator can recover it by revoking the stale device record and reinstalling.
- **Support diagnostics explain memory pressure more clearly.** Diagnostic bundles and support snapshots now distinguish live memory, reserved-but-unused capacity, native memory, and process-tree size, making high-load investigations more accurate.

### Fixed

- **Security hardening: Enrollment tokens are protected from unsafe destinations.** AgenShield now refuses invalid server URLs, remote cleartext enrollment, URLs with embedded credentials, and redirects that could replay an enrollment token to an unexpected host.
- **Security hardening: Active devices cannot be displaced by forced re-registration.** A still-syncing device now rejects forced registration attempts, so a campaign token cannot be used to knock a healthy device offline; administrators should remove the device first when re-enrollment is intentional.
- **Security hardening: Local admin credentials are better protected.** The daemon now keeps its full admin token root-owned, rejects untrusted token files and unsafe token-write targets, and lets local AgenShield components authenticate through the daemon’s local socket instead of reading the token from disk.
- **Security hardening: Device revocation checks no longer follow unsafe redirects.** Cloud check-ins that can stand a device down now fail closed on redirects instead of carrying device-authenticated traffic to an unexpected destination.
- **Removed Macs no longer keep enforcing stale policy forever.** A removed device now fails open instead of continuing to apply the last policy it received with no way to update or clear it.
- **Removed Macs stand down sooner after revocation.** When an administrator removes a device, AgenShield now recognizes the revoked state through regular health and sync check-ins, reducing the worst-case stale-policy window from about 30 minutes to a few minutes when the Mac is online.
- **Removed Macs no longer silently re-enroll from old MDM state.** Recovery now requires an explicit fresh enrollment token, preventing a removed device from rejoining unexpectedly through a previously installed profile.
- **Enrollment failures are no longer hidden behind successful install messages.** If the cloud already holds a record for a Mac that no longer has its local identity, the installer now fails clearly, avoids writing a false setup-complete state, and tells administrators to revoke the stale device record before reinstalling.
- **Uninstall now reports cloud deregistration failures accurately.** If AgenShield cannot release the Mac’s cloud record during uninstall, it warns that an administrator must revoke the device in the portal instead of saying deregistration succeeded.
- **Re-allowed managed settings are cleared from disk.** If an administrator turns a managed agent setting back to Allow, AgenShield now removes the previously enforced key from the agent’s managed settings file, including when the surrounding policy is in monitor mode.
- **In-app upgrades recover on MDM-installed Macs.** Approving an update from the desktop app no longer fails with “AgenShield has not been set up yet” when setup state was created by a root or MDM install, and the macOS password prompt now clearly identifies the AgenShield update being installed.
- **Notifications now open the right place in AgenShield.** Clicking a macOS notification now opens the desktop dashboard and focuses the relevant Activity, agent resource, or Workspaces detail instead of sending the user to a broken localhost browser tab.
- **Notifications are less noisy and safer to read.** Packaged macOS installs no longer show duplicate security banners for the same event, and blocked network, file, and command notifications now use concise descriptions that avoid leaving full URLs, paths, or command arguments in Notification Center.
- **Agent resource catalogs self-heal after drift.** If the cloud no longer has a resource record that the Mac still tracks, AgenShield now detects the mismatch, relinks known entries, and re-sends only missing resources so approvals and reviews do not stay stale indefinitely.
- **High process churn no longer leaves unbounded trace state behind.** During large agent process storms, AgenShield now caps and reclaims process-attribution state so daemon memory and persisted trace data stay bounded.
- **Healthy Macs no longer appear Drifted just because policy is quiet.** The Devices view now uses the latest health, heartbeat, or policy check-in signal, so Macs that are reporting normally stay Online even when policy has not changed; new troubleshooting guidance explains how to distinguish a genuinely stale device from the former false positive.
- **Enrollment status is more accurate when setup is incomplete.** AgenShield now distinguishes an unenrolled device from one that is enrolled and waiting for policy, and avoids reporting storage-read failures as definite enrollment failures.


_macOS (Apple Silicon / arm64) is the supported platform for this release. Windows support is in alpha and not yet available for production use._



## v2026.8.3 - 2026-08-20


### New

- **Network lockout detection and recovery.** AgenShield now detects a rare macOS network-filter dead session where traffic could be held without reaching the filter, then escalates through bounded recovery steps to restore connectivity while preserving protection whenever possible.
- **MDM policy-block detection.** On managed Macs, AgenShield now detects when organization policy blocks the required system extensions before approval can appear, stops waiting on System Settings, and shows clear remediation in the app, installer, doctor output, diagnostics, and troubleshooting docs.
- **Richer alert triage in the desktop app.** The Alerts card now shows readable alert rows with severity, description, affected agent, and time, opens a detailed side panel with the originating event context, and supports dismissing one alert or all alerts at once.
- **System-wide CLI status report.** `agenshield status` now gives admins a read-only endpoint report covering daemon health, crash reports, policy bundle, enrollment, signed-in user, extension and network enforcement checks, worker health, and installed AI agents. For scripted consumers, `status --json` now emits the new system-report shape.

### Improved

- **Fewer macOS background-item notifications during upgrades.** Install and background-service updates now avoid rewriting unchanged launch items and reduce unnecessary launch restarts, cutting down on macOS “Background Items Added” churn.
- **Safer network-filter healing.** AgenShield now waits for a sustained healthy period before re-arming filter restarts and spaces restart attempts apart, reducing interruptions to long-running network sessions.
- **Clearer troubleshooting signals.** Diagnostics and the desktop app now better identify when the network filter may be holding traffic, making support investigations faster when connectivity stops after an update.
- **Public docs match the current policy model.** The documentation now describes policy-governed agents, Frontegg Portal workflows, current app status indicators, install and uninstall behavior, MITM CA handling, emergency-disable recovery, and practical policy examples.

### Fixed

- **Rare network loss after an update.** A fresh install or upgrade no longer toggles the macOS network filter too early during its fail-open health gate, avoiding a dead filter session that could temporarily block all network traffic.
- **Duplicate network-filter consent prompts.** AgenShield now coordinates consent-triggering filter changes across app processes so users should see only one prompt at a time.
- **Update retry churn.** Automatic update attempts now keep their retry guard across daemon restarts, preventing repeated non-converging upgrade attempts from cycling background services.
- **Policy updates after fresh publishes.** A forced cloud sync now reaches the authenticated control plane even when an edge-cached policy pointer briefly lags behind, reducing delays after new policy changes and during post-upgrade checks.
- **More accurate status and doctor output.** Status and doctor checks no longer report healthy results when cloud connectivity, worker status, crash-report access, or enforcement state is actually unavailable or unknown, and `doctor --json` now emits JSON correctly.
- **Security hardening:** Equal-priority policy rules now resolve deterministically across enforcement engines, with enforcing rules taking precedence over audit or monitor twins, so a stale monitor rule cannot weaken an enforce rule. The CLI also refuses to send local admin authorization to non-local daemon hosts.


_macOS (Apple Silicon / arm64) is the supported platform for this release. Windows support is in alpha and not yet available for production use._



## v2026.8.2 - 2026-08-19


### New

- **MCP server controls:** Admins can now allow, deny, monitor, and enforce MCP server usage across the fleet, including default-deny posture, native Claude Code settings lockdown, gateway provisioning, and blocked-tool hiding.

- **Duplicate network filter repair:** AgenShield now detects duplicate macOS Network Filter entries, reports the condition in device health and the desktop app, and offers a guided repair path. Upgrades also attempt a safe automatic cleanup when the duplicate state is definitive.

### Improved

- **Network inspection coverage:** Body inspection now handles compressed request and response bodies, supports larger inspected uploads, and bounds expensive parsing so large or unusual traffic does not stall inspection.

- **MCP inspection compatibility:** AgenShield recognizes newer stateless MCP traffic and can enforce MCP policy without relying only on older session-handshake behavior.

- **Settings compliance visibility:** Settings enforcement now reports compliant, applied, and failed states to fleet telemetry with sensitive values redacted, so admins can distinguish a healthy control from a silent endpoint.

- **CA trust visibility:** Device health now reports when the AgenShield inspection CA is present but not trusted system-wide, allowing admins to spot certificate trust installation problems from fleet health data.

- **Installation and upgrade flow:** The guided macOS approval flow now separates Endpoint Security, Full Disk Access, Network Filter, and Transparent Proxy steps more reliably, avoids racing macOS network-extension saves, and keeps the dashboard available after install attempts.

- **Performance under network load:** Network policy evaluation now does more rule preparation ahead of time, reducing per-flow work on the macOS network path.

### Fixed

- **Security hardening:** Decrypted inspected request bodies are no longer sent in telemetry by default, inspected HTTPS certificates are reissued before cached leaf certificates expire, uninstall removes only AgenShield-issued trust roots, and JWT secret detection better avoids false positives for legitimate vendor-bound tokens.

- **Policy updates keep applying during signature upgrades.** Adding newly protected policy fields no longer causes already-released endpoints to reject policy bundles. AgenShield now verifies the strongest available bundle signature while preserving compatibility with older clients, so fleets continue receiving policy updates without weakening tamper protection.

- **Automatic shielding now takes effect.** A policy that requires an agent to be shielded could fail immediately after being triggered, leaving the agent unprotected. Required shielding is now applied correctly, and a refusal is reported distinctly from a slow attempt.

- **Admin sessions no longer expire while the service is running.** Local credentials are now refreshed before they expire, so CLI commands and agent launches keep working after AgenShield has been running for a long period.

- **Rejected credentials are reported accurately.** A rejected credential refresh no longer silently falls back to the credential that was just rejected, and now returns a clear, retryable error.

- **Approved MCP servers load correctly:** Claude Code managed settings are now written in the format Claude Code accepts, so approved MCP servers are no longer accidentally blocked by an empty effective allowlist.

- **Policy changes are retained correctly:** Local policy saves, edits, resource limits, and corrupt policy rows are handled more defensively so one failed or malformed rule cannot silently drop unrelated enforcement.

- **Agent sessions are detected more reliably:** Running Claude Code sessions are now found even when the process title differs from the binary name, improving shielding and policy attribution.

- **Expired sessions are clearer:** When a dashboard session expires, the app now says that directly and records the authentication rejection without exposing tokens.

- **Resource usage rankings are more accurate:** Workspace resource counts no longer treat agent startup enumeration as real usage, making "most-used resources" less inflated.

- **Deny notifications are less noisy:** Repeated blocked network attempts are throttled and summarized so enforcement remains visible without flooding the desktop.

- **Agent operational access is preserved under tighter policies:** Built-in access needed for supported agents to authenticate and update is preserved when network policy is narrowed, while telemetry-style endpoints remain governed by policy.

_macOS (Apple Silicon / arm64) is the supported platform for this release. Windows support is in alpha and not yet available for production use._



## v2026.7.16 - 2026-07-17


### New

- **Richer support diagnostics.** Support snapshots now include detailed memory attribution and extension-readiness counters, giving admins and support clearer evidence when investigating resource use or macOS protection state.

### Improved

- **Lower daemon memory use.** The packaged daemon now uses a smaller release build and loads worker code only when needed, reducing validated cold-start memory by about 45 MB and loaded-session memory by about 59 MB.
- **Better responsiveness under load.** More disk, keychain, policy, audit, storage, settings, MCP, and workspace-permission work now runs asynchronously, reducing stalls during telemetry upload, policy refresh, and active enforcement.
- **More accurate system-extension health.** Transient macOS probe failures are now reported as unknown instead of being mistaken for missing extensions, FDA problems, or provider failures.

### Fixed

- **Host enforcement no longer flaps during temporary macOS probe failures.** Brief probe timeouts no longer cause AgenShield to rewrite extension configuration, churn extension reloads, or temporarily disarm host/root enforcement after a session is confirmed.
- **Cleaner agent activity timelines.** AgenShield no longer records its own housekeeping commands as agent activity when the daemon is restarted from an agent-owned terminal.
- **Fewer false-positive secret findings.** Secrets sent to their cataloged expected origin are no longer flagged as exposed; blocked secrets and wrong-destination secrets still surface as critical findings.

_macOS (Apple Silicon / arm64) only._



## v2026.7.15 - 2026-07-16


### New

- **Guided activation:** `agenshield activate` now walks users through Endpoint Security, Network Extension, and Full Disk Access approval, then verifies that protection is actually enforcing before calling activation complete.

### Improved

- **Faster agent attribution under load:** AgenShield now uses a lower-overhead process attribution path for enforcement and telemetry, reducing churn during busy agent sessions and improving accuracy for short-lived child processes.
- **Security hardening:** Production installs now keep the daemon’s diagnostic inspector closed by default, reducing local exposure of sensitive daemon memory and credentials.

### Fixed

- **Endpoint Security enforcement stays armed after upgrades:** In-place upgrades no longer leave host/root execution enforcement silently unarmed if configuration is briefly unavailable during restart, and status now reports enforcement only after the extension is truly ready.
- **Certificate trust repair on newer macOS versions:** When the network inspection certificate is installed but not trusted, AgenShield can now complete trust through an interactive admin approval flow, retry after login, and surface a menubar “Trust Certificate” action.

_macOS (Apple Silicon / arm64) only._



## v2026.7.14 - 2026-07-15


### New

- **Emergency disable now covers network inspection.** When an admin engages emergency disable, AgenShield now stops intercepting new inspected connections and releases already claimed connections so apps can reconnect directly while recovery is active.

### Improved

- **Recovery resumes enforcement with fresh process state.** Clearing emergency disable now rebuilds process attribution before enforcement resumes, reducing stale policy decisions after a recovery window.
- **Better resilience during event spikes.** AgenShield now avoids blocking enforcement on slow macOS identity checks, coalesces high-churn process updates, and reduces background scan pressure during busy agent sessions.
- **Faster self-healing for stalled enforcement.** If enforcement work stalls, AgenShield now recycles the affected enforcement client automatically before macOS deadlines are missed.
- **More reliable remote recovery.** Emergency-disable engage and clear commands now retry until AgenShield confirms they actually took effect, reducing false “recovered” states in admin workflows.

### Fixed

- **Crash alerts are no longer repeated after restarts.** AgenShield now remembers already reported enforcement crashes, ignores reports from previous boots or older builds, and only marks crash reports handled after telemetry accepts them.
- **Security hardening:** AgenShield now honors emergency-disable only when the legitimate root-owned recovery marker is present and rejects stale or invalid markers consistently.
- **Policy reloads are less likely to block enforcement.** Cache clearing and reload work now run through bounded background paths instead of competing with live enforcement decisions.
- **Workspace security scans no longer overlap.** Full scans are serialized and fallback polling is rate-limited, reducing duplicate quarantine errors and CPU or disk spikes in large workspaces.

_macOS (Apple Silicon / arm64) only._



## v2026.7.13 - 2026-07-15


### New

- **Release notes review before upgrades.** In-app updates now show the target version’s release notes and require approval before AgenShield starts the upgrade.
- **Security hardening:** Cloud-managed network inspection controls for SNI binding, QUIC/UDP handling, DNS fast-allow behavior, IP-literal diversion, and no-ClientHello traffic now reach the signed macOS network configuration. DNS resolver allowlists are derived locally from macOS, so cloud policy cannot spoof a device’s resolver list.

### Improved

- **Daemon resilience under heavy activity.** High-volume endpoint and network event bursts are now processed in bounded batches with backpressure, reducing the chance that the daemon, desktop app, or status checks become unresponsive during large agent workloads.
- **Support diagnostics are more actionable.** Support bundles now include process resource usage, short-timeout daemon status, runtime queue counters, and memory attribution by worker so admins can diagnose slowdowns or high memory use faster.
- **Policies are easier to scan.** The Policies view now shows readable rule summaries, action labels, disabled state, and inline patterns while keeping raw JSON available for deeper inspection.
- **Full Disk Access guidance is more precise.** AgenShield now opens the macOS Full Disk Access settings only when it has positive evidence that permission is actually missing.

### Fixed

- **Network targets are attributed more accurately.** QUIC/UDP and fallback TCP observations are now correlated so network telemetry avoids duplicate bare-IP targets when the hostname is known, while ambiguous DNS matches remain safely reported as IPs.
- **Update checks stay on the correct release path.** Stable installs are no longer offered pre-releases, and alpha, beta, or release-candidate installs can move forward to a newer stable release when one is available.
- **Endpoint health messages no longer mislabel generic failures as Full Disk Access issues.** When the Endpoint Security extension is not running or cannot be verified, AgenShield now reports that condition directly instead of sending admins to fix a permission that may already be granted.
- **Packaged daemon builds include all required worker assets.** The standalone daemon now validates that every embedded worker is present before release, preventing packaged builds from failing at startup because of missing worker files.

_macOS (Apple Silicon / arm64) only._



## v2026.7.11 - 2026-07-14

<!-- CURSOR_SUMMARY -->
> [!NOTE]
> **Medium Risk**
> Weakens a release safety gate that was meant to block RSS/cold-start regressions; releases can ship while the perf job is red, though the documented failure is artifact-related not product-related.
> 
> **Overview**
> **Unblocks releases** by decoupling `daemon-perf-gate` from publish jobs: `finalize` and `npm-publish` no longer list it in `needs:`, and the explicit `needs.daemon-perf-gate.result == 'success'` check was removed from `npm-publish`'s `always()` condition.
> 
> The **daemon perf job still runs** and can fail red for visibility; only the hard release block is lifted. Workflow comments document this as **temporary (2026-07-14)**: the gate is failing on a **CI harness gap** (the `dist-cli` tarball omits `native/better_sqlite3.node`, so the staged daemon cannot load SQLite—not a shipped `.pkg` regression). **Fix forward** is to bundle the native module (or set `BETTER_SQLITE3_BINDING` in staging), then restore `daemon-perf-gate` on `finalize`/`npm-publish` `needs:` and the npm `if:` clause.
> 
> <sup>Reviewed by [Cursor Bugbot](https://cursor.com/bugbot) for commit f953d7b7cbd6ef8dd36ca0b3a43f3eb0cb262900. Bugbot is set up for automated code reviews on this repo. Configure [here](https://www.cursor.com/dashboard/bugbot).</sup>
<!-- /CURSOR_SUMMARY -->


## v2026.7.9 - 2026-07-13


### New

- **Remote MCP server visibility.** AgenShield can now detect remote MCP servers used over the network, report their tool inventories to the dashboard, and mark servers that cannot be inspected because they reject inspection certificates.

### Improved

- **Faster, more reliable upgrades.** `agenshield install` and `agenshield upgrade` now download the signed macOS package from the AgenShield asset CDN first, verify it, and fall back automatically if needed.
- **Stronger policy integrity checks.** Policy bundles are now signature-verified before macOS enforcement components use them, with downgrade protection to prevent older unsigned policy data from being accepted.
- **More reliable process attribution.** AgenShield now tracks agent and network activity more accurately when macOS process IDs are reused, parent processes exit, or agents were already running before AgenShield started.

### Fixed

- **MCP tool inventories appear correctly.** Fixed several issues that could show MCP servers in the dashboard with empty tool lists, including large tool responses and both JSON and event-stream MCP transports.
- **MCP inspection no longer breaks TLS connections.** Fixed certificate generation and hostname recovery issues that could cause certificate-name errors, reset inspected MCP traffic, or require users to restart terminal sessions.
- **Existing TLS connections no longer hang during inspection.** Connections that cannot safely be inspected now pass through promptly instead of waiting around 30 seconds for handshake data that will never arrive.
- **Denied host agents are enforced.** Explicit host-scoped deny policies now block matching agents launched directly on the host, including root launches, and stop already-running matching agents while preserving system-process protections.
- **Inspection certificates stay trusted for spawned agents.** Fixed a race that could leave an agent with a stale AgenShield inspection CA file and cause certificate verification failures.
- **Process enforcement events are accurate.** AgenShield no longer reports a process as killed when macOS refused the termination or the process continued running.

_macOS (Apple Silicon / arm64) only._



## v2026.7.8 - 2026-07-09


### Fixed

- **Monitor mode now observes agent network activity without blocking it.** Agent process protection no longer forces network enforcement when a policy bundle is set to monitor, so admins can build and review network envelopes without unexpectedly cutting off agent traffic.

- **Observe-only network handling is more reliable during startup and reloads.** If AgenShield loses track of an in-flight connection during startup, reload, or provider recovery, monitor mode now allows the flow to continue instead of treating it as a block.

- **The desktop dashboard no longer gets stuck as unauthorized on first launch.** After installation, the desktop app now waits for the daemon to finish starting and connects automatically instead of requiring a manual app restart.

_macOS (Apple Silicon / arm64) only._



## v2026.7.7 - 2026-07-08


### Fixed

- **Certificate and keychain setup is more reliable on macOS 26.5 and later.** AgenShield now runs certificate-authority and Keychain operations through the signed app bundle, preventing macOS from terminating them during certificate generation, updates, and uninstall cleanup; transient launch failures during setup are retried automatically.

_macOS (Apple Silicon / arm64) only._



## v2026.7.6 - 2026-07-07


### Fixed

- **TLS inspection setup is more reliable after install or login.** AgenShield now retries a transient macOS helper launch failure during CA generation, reducing cases where trusted certificate setup was delayed until a later policy refresh.

_macOS (Apple Silicon / arm64) only._



## v2026.7.4 - 2026-07-07


### New

- **Lightweight MDM deployment package:** Admins can now push a small bootstrap installer instead of the full AgenShield installer. The endpoint downloads and verifies the full package itself, supports pinned versions from managed preferences, refuses downgrades, and runs headlessly for MDM installs.
- **MDM inventory correlation:** Enrollment now reports the device hardware serial number and whether AgenShield was provisioned by MDM or installed manually, helping admins match AgenShield installs to Intune or Jamf device records.
- **First-party release downloads:** AgenShield release artifacts can now be served from a first-party download endpoint with GitHub Releases as a fallback, making enterprise egress allowlisting easier.

### Improved

- **Update progress is more accurate:** Dashboard-initiated upgrades now receive structured progress with real download percentages and clearer lifecycle phases, so the update experience is less dependent on log-message guessing.
- **Upgrade failures are surfaced correctly:** Upgrade flows now report failed update steps and background-service restart failures as real failures instead of appearing successful.

### Fixed

- **Hardware serials backfill reliably:** macOS health reporting now reads serial numbers from a source that includes them, so existing enrolled devices can report serials on heartbeat without re-enrollment.

_macOS (Apple Silicon / arm64) only._



## v2026.7.3 - 2026-07-06


### New

- **Background update checks and install prompts.** AgenShield now checks for new releases while the dashboard is closed, shows update availability in the menu bar, and lets users start installation from the notification or popover.
- **Admin-driven endpoint updates.** Endpoints now support automatic updates and signed cloud-initiated update commands, including version-pinned rollout or rollback workflows.
- **Richer menu bar status.** The menu bar popover now shows protection posture, cloud and daemon state, open alerts, detected agents, protected resources, and live system metrics in one view.

### Improved

- **Granular monitor-mode controls.** Security admins can move specific enforcement actions into observe-only mode while still seeing what would have been denied or killed.
- **Enforcement actions are easier to audit.** Endpoint denies and kills now create structured alerts with appropriate severity instead of appearing only in local logs.
- **Activity views load faster on busy endpoints.** Profile-specific activity history now scales with the selected profile rather than the full activity table.
- **More resilient managed installs.** MDM and first-login activation flows are better at completing system extension setup and recovering the network protection layer when macOS reports an incomplete or stale extension state.

### Fixed

- **Managed Macs no longer show a generic “sh” background item.** AgenShield’s certificate-trust helper is now attributed to the signed AgenShield binary, so Login Items and background-item prompts identify it as AgenShield.
- **Fewer false positives on source-code filenames.** Files such as code or documentation with names containing words like “token” or “password” are no longer treated as secrets solely because of the filename, while exact secret files, key files, sensitive folders, and configured sensitive patterns remain protected.
- **Security hardening.** Network filtering now keeps the last known good protected-user configuration after a failed or tampered reload, and configuration signature handling is stricter.
- **Long-lived network sessions survive policy refreshes more reliably.** Reused connections such as streaming HTTP and MCP traffic are no longer dropped simply because one direction of the flow completed.
- **Update preferences now persist correctly.** The auto-update setting is saved reliably instead of being hidden behind older duplicate configuration rows.

_macOS (Apple Silicon / arm64) only._



## v2026.7.2 - 2026-07-04


### New

- **Zero-touch MDM deployment:** Admins can now deploy AgenShield with managed preferences, approval profiles, and the signed installer in any order; endpoints enroll and activate without a user present.
- **Passwordless in-app upgrades:** The desktop app can now start upgrades through the privileged daemon, show upgrade progress, and surface upgrade logs when troubleshooting is needed.
- **MCP server visibility:** The desktop app now has a dedicated MCP servers view, and AgenShield can detect configured, launched, and observed MCP servers more reliably.
- **MCP inspection groundwork:** AgenShield can now capture MCP server identity and tool inventory from inspected traffic without collecting tool results.
- **Support system status:** The Support page now includes a collapsible system status snapshot with daemon, extension, proxy, certificate, enrollment, and recent crash details for admins.

### Improved

- **Dashboard navigation is clearer:** Agents, policies, workspaces, MCP servers, resources, events, and support information are now separated into focused views with cleaner summaries.
- **Agent posture is easier to read:** The Agents page now combines detection, shielding, managed status, and run-control posture in one table instead of duplicating rows.
- **Workspace inventory is more accurate:** Nested project folders now roll up under their parent workspace, and workspaces discovered by resource scanning appear even when no grant exists.
- **Managed policies are less noisy:** Resource approval rules are hidden from the policy summaries and remain visible in the resource-focused views where they belong.
- **Resource usage telemetry is quieter:** Repeated resource usage observations are batched so cloud feeds show useful activity without flooding admins with many same-second entries.
- **Upgrade feedback is clearer:** CLI downloads now show stable progress, desktop upgrades preserve useful log output, and retry attempts keep the intended target version.
- **Installer and diagnostics output is cleaner:** Install scripts avoid misleading terminal errors, hide stale system-extension rows, and diagnostics better report certificate trust and relevant logs.

### Fixed

- **In-app upgrades now verify the installed version.** AgenShield no longer reports “Upgrade complete” when the requested version was not actually installed.
- **Upgrade cutover is more reliable.** Upgrades now better handle launchd timing so the daemon is not left unloaded after replacing an installed version.
- **Installed agents are detected correctly.** Agents that are installed but idle no longer appear as “not detected,” and filesystem rules no longer incorrectly change whether an agent is allowed to run.
- **Security hardening:** AgenShield now detects pressure from macOS code-signing checks and backs off safely, preventing enforcement sweeps from stalling host login or normal process launches.
- **MCP reports reach the cloud after startup.** MCP detections and resource reports seen before cloud sync is ready are queued and flushed instead of being dropped.
- **MCP inventory no longer merges distinct servers.** Servers that share a URL but differ by configuration or credentials remain separate, and multiple source locations are preserved.
- **MCP and workspace scans cover more layouts.** AgenShield now finds MCP configs and skills in more workspace roots, including sibling repos and parent folders that do not use git markers.
- **Certificate handling is safer.** Concurrent certificate authority loading no longer risks mismatched certificate/key pairs that could break inspected TLS connections.
- **False enforcement on AgenShield’s own checks is avoided.** The enforcer no longer kills daemon-spawned agent version probes under root-scoped rules.
- **Agent filters and UI controls behave better.** The Agents page no longer shows a false “No agents match” while detection is still loading, and banners, buttons, sidebar text, and window dragging have been polished.

_macOS (Apple Silicon / arm64) only._



## v2026.7.0 - 2026-07-01


### New

- **MCP activity visibility:** AgenShield now detects Model Context Protocol (MCP) server launches and MCP-over-HTTP activity, including tool calls, so admins can see which agents are using which MCP servers and tools. This is observe-only and records tool names, not tool arguments or results.
- **Workspace dependency inventory:** AgenShield now reports each discovered workspace’s declared npm dependencies and detected package manager, giving admins better context about what agents are working with.
- **Agent resource usage signals:** AgenShield now tracks how often agent skills, rules, instructions, and related resources are observed, including user-level resources, so admins can identify the most-used resources by agent.

### Improved

- **Lower-downtime upgrades:** macOS package upgrades now keep the daemon, menu bar app, and privilege helper running through most of the install, then perform a single cutover near the end. This reduces the upgrade interruption window from the full install period to a short restart.
- **Clearer menu bar health:** The menu bar now shows cloud-link health for enrolled devices, surfaces unhealthy sync status in the header, and offers a direct Full Disk Access settings shortcut when Endpoint Security is not functional.
- **More useful health reporting:** Health checks now include the specific unhealthy components that caused a warning, making dashboard status easier to diagnose.
- **Clearer network activity labels:** SNI-less or IP-literal network flows can now be labeled with the matching DNS hostname when available, so shadowed destinations are easier to understand.
- **Security hardening:** Upgrades now require trusted Frontegg-signed packages, mandatory production checksums, HTTPS-only redirects, safer enrollment-file handling, bounded MCP parsing, spoof-resistant MCP direction checks, rate limits, and log sanitization.

### Fixed

- **Daemon slowdown from stale process tracking:** AgenShield now prunes dead process records more reliably, preventing process-tree growth that could stall the daemon event loop and slow agent launches.
- **Failed upgrades no longer look successful:** The CLI now verifies that the daemon restarted on the expected version after a package upgrade and reports recovery steps if the cutover did not complete.
- **Cloud sync no longer stalls on missing home directories:** Local user sync now always supplies a usable home directory, avoiding sync rejection that could leave devices stuck in an “awaiting first device” or disconnected cloud-link state.
- **User attribution for telemetry is more accurate:** Telemetry now uses the correct environment vendor identity and refreshes user attribution from the current session token when available.
- **User-level skill usage now appears in usage rankings:** Global and user-scoped skills and rules are now counted in resource usage telemetry, not only workspace-scoped resources.

_macOS (Apple Silicon / arm64) only._



## v2026.7.1 - 2026-07-01


### New

- **MCP activity visibility:** AgenShield now detects Model Context Protocol (MCP) server launches and MCP-over-HTTP activity, including tool calls, so admins can see which agents are using which MCP servers and tools. This is observe-only and records tool names, not tool arguments or results.
- **Workspace dependency inventory:** AgenShield now reports each discovered workspace’s declared npm dependencies and detected package manager, giving admins better context about what agents are working with.
- **Agent resource usage signals:** AgenShield now tracks how often agent skills, rules, instructions, and related resources are observed, including user-level resources, so admins can identify the most-used resources by agent.

### Improved

- **Lower-downtime upgrades:** macOS package upgrades now keep the daemon, menu bar app, and privilege helper running through most of the install, then perform a single cutover near the end. This reduces the upgrade interruption window from the full install period to a short restart.
- **Clearer menu bar health:** The menu bar now shows cloud-link health for enrolled devices, surfaces unhealthy sync status in the header, and offers a direct Full Disk Access settings shortcut when Endpoint Security is not functional.
- **More useful health reporting:** Health checks now include the specific unhealthy components that caused a warning, making dashboard status easier to diagnose.
- **Clearer network activity labels:** SNI-less or IP-literal network flows can now be labeled with the matching DNS hostname when available, so shadowed destinations are easier to understand.
- **Security hardening:** Upgrades now require trusted Frontegg-signed packages, mandatory production checksums, HTTPS-only redirects, safer enrollment-file handling, bounded MCP parsing, spoof-resistant MCP direction checks, rate limits, and log sanitization.

### Fixed

- **Daemon slowdown from stale process tracking:** AgenShield now prunes dead process records more reliably, preventing process-tree growth that could stall the daemon event loop and slow agent launches.
- **Failed upgrades no longer look successful:** The CLI now verifies that the daemon restarted on the expected version after a package upgrade and reports recovery steps if the cutover did not complete.
- **Cloud sync no longer stalls on missing home directories:** Local user sync now always supplies a usable home directory, avoiding sync rejection that could leave devices stuck in an “awaiting first device” or disconnected cloud-link state.
- **User attribution for telemetry is more accurate:** Telemetry now uses the correct environment vendor identity and refreshes user attribution from the current session token when available.
- **User-level skill usage now appears in usage rankings:** Global and user-scoped skills and rules are now counted in resource usage telemetry, not only workspace-scoped resources.

_macOS (Apple Silicon / arm64) only._



## v2026.6.6 - 2026-06-29


### New

- **In-app updates:** The desktop dashboard now shows available releases, links to release notes, and can start an AgenShield upgrade through the native macOS admin prompt.

### Improved

- **Security hardening:** AgenShield now keeps the last valid enforcement policy active if a reload fails, refuses to mark failed policy deliveries as applied, tightens local request identity checks, fails closed when TLS inspection keys cannot load unexpectedly, and reduces sensitive cloud-sync detail in default logs.
- **More reliable enforcement under load:** Policy and configuration reloads are safer during concurrent activity, host process attribution is cached more efficiently, and high-volume event reporting now applies backpressure instead of allowing unbounded memory growth.
- **Faster TLS inspection:** Generated inspection certificates now use a lower-latency key type, reducing connection overhead when new per-site certificates are minted.
- **More accurate cloud reporting:** AgenShield now reports the logged-in Mac user more reliably, sends telemetry under the correct tenant identity, and uses the correct per-application sign-in host during authentication.
- **MCP monitoring updates without restart:** Newly added or removed cloud-managed agent profiles are reflected in MCP monitoring after policy updates, without requiring a daemon restart.

### Fixed

- **Claude Code settings stay readable:** AgenShield no longer leaves Claude Code settings owned or permissioned in a way that prevents the signed-in user from reading them, and it heals existing affected files.
- **Update retry controls recover sooner:** If an upgrade is already in progress, the dashboard no longer disables update controls for a full fresh update window before allowing a real retry.
- **Sensitive-file matching is more accurate:** Sensitive filenames and extensions are now matched case-insensitively, while broad secret-related substring checks are scoped more narrowly to avoid unnecessary enforcement work on unrelated paths.
- **Process tracing is more stable:** Running process start times are parsed correctly on macOS, preventing long-running agent sessions from being split into separate traces during reseeding.

_macOS (Apple Silicon / arm64) only._



## v2026.6.5 - 2026-06-29


### New

- **One-click diagnostics for support.** The desktop app can now save a complete diagnostics `.zip` with AgenShield logs, extension status, Full Disk Access posture, proxy and certificate checks, daemon/cloud status, crash reports, and local user context.
- **Local user visibility.** The Overview dashboard now shows the macOS users AgenShield knows about, including the active console session, so admins can verify the machine context after install.
- **Clear enforcement status in the app.** AgenShield now shows a prominent alert when endpoint or network enforcement is not active, including a direct path to Full Disk Access settings when that is the likely fix.

### Improved

- **Security hardening:** Cloud signing-key rotation now works from a built-in trust anchor, rejected policy bundles no longer mark themselves as applied, and devices periodically re-pull full policy so signing or sync recovery can heal without re-enrollment.
- **Install and upgrade recovery are smoother.** The macOS installer now uses native notifications for required approvals, waits less time before continuing when Full Disk Access is not yet granted, and clears stale prior-version enforcement-disable markers when the newly installed version can safely enforce.
- **Large resource inventories are easier to review.** Skills and MCP resource lists now load in pages, keep true totals visible, prioritize items that need attention, and avoid flicker during discovery updates.
- **Diagnostics are more complete.** Support bundles now include the logged-in user's desktop logs, crash reports, and certificate checks even when AgenShield is running as a root LaunchDaemon.

### Fixed

- **Sign-in opens the right hosted login.** OAuth login now targets the AgenShield application configuration and fails clearly if enrollment metadata is missing, instead of routing users to the wrong portal or returning an opaque invalid-client error.
- **Emergency-disable recovery guidance is reachable.** `agenshield doctor --fix` can recover local enforcement when possible and now reports when an extension immediately re-disables itself because the installed build still needs a fix.
- **User attribution no longer appears as root.** Telemetry, MCP servers, and resource catalog entries now attribute activity to the owning macOS user where AgenShield can determine it.
- **Uninstall completes with less delay.** Profile teardown avoids unnecessary privileged wait steps during process cleanup.

_macOS (Apple Silicon / arm64) only._



## v2026.6.3 - 2026-06-29


### New

- **One-click diagnostics for support.** The desktop app can now save a complete diagnostics `.zip` with AgenShield logs, extension status, Full Disk Access posture, proxy and certificate checks, daemon/cloud status, crash reports, and local user context.
- **Local user visibility.** The Overview dashboard now shows the macOS users AgenShield knows about, including the active console session, so admins can verify the machine context after install.
- **Clear enforcement status in the app.** AgenShield now shows a prominent alert when endpoint or network enforcement is not active, including a direct path to Full Disk Access settings when that is the likely fix.

### Improved

- **Security hardening:** Cloud signing-key rotation now works from a built-in trust anchor, rejected policy bundles no longer mark themselves as applied, and devices periodically re-pull full policy so signing or sync recovery can heal without re-enrollment.
- **Install and upgrade recovery are smoother.** The macOS installer now uses native notifications for required approvals, waits less time before continuing when Full Disk Access is not yet granted, and clears stale prior-version enforcement-disable markers when the newly installed version can safely enforce.
- **Large resource inventories are easier to review.** Skills and MCP resource lists now load in pages, keep true totals visible, prioritize items that need attention, and avoid flicker during discovery updates.
- **Diagnostics are more complete.** Support bundles now include the logged-in user's desktop logs, crash reports, and certificate checks even when AgenShield is running as a root LaunchDaemon.

### Fixed

- **Sign-in opens the right hosted login.** OAuth login now targets the AgenShield application configuration and fails clearly if enrollment metadata is missing, instead of routing users to the wrong portal or returning an opaque invalid-client error.
- **Emergency-disable recovery guidance is reachable.** `agenshield doctor --fix` can recover local enforcement when possible and now reports when an extension immediately re-disables itself because the installed build still needs a fix.
- **User attribution no longer appears as root.** Telemetry, MCP servers, and resource catalog entries now attribute activity to the owning macOS user where AgenShield can determine it.
- **Uninstall completes with less delay.** Profile teardown avoids unnecessary privileged wait steps during process cleanup.

_macOS (Apple Silicon / arm64) only._



## v2026.6.4 - 2026-06-28


### New

- **One-click diagnostics for support.** The desktop app can now save a complete diagnostics `.zip` with AgenShield logs, extension status, Full Disk Access posture, proxy and certificate checks, daemon/cloud status, crash reports, and local user context.
- **Local user visibility.** The Overview dashboard now shows the macOS users AgenShield knows about, including the active console session, so admins can verify the machine context after install.
- **Clear enforcement status in the app.** AgenShield now shows a prominent alert when endpoint or network enforcement is not active, including a direct path to Full Disk Access settings when that is the likely fix.

### Improved

- **Security hardening:** Cloud signing-key rotation now works from a built-in trust anchor, rejected policy bundles no longer mark themselves as applied, and devices periodically re-pull full policy so signing or sync recovery can heal without re-enrollment.
- **Install and upgrade recovery are smoother.** The macOS installer now uses native notifications for required approvals, waits less time before continuing when Full Disk Access is not yet granted, and clears stale prior-version enforcement-disable markers when the newly installed version can safely enforce.
- **Large resource inventories are easier to review.** Skills and MCP resource lists now load in pages, keep true totals visible, prioritize items that need attention, and avoid flicker during discovery updates.
- **Diagnostics are more complete.** Support bundles now include the logged-in user's desktop logs, crash reports, and certificate checks even when AgenShield is running as a root LaunchDaemon.

### Fixed

- **Sign-in opens the right hosted login.** OAuth login now targets the AgenShield application configuration and fails clearly if enrollment metadata is missing, instead of routing users to the wrong portal or returning an opaque invalid-client error.
- **Emergency-disable recovery guidance is reachable.** `agenshield doctor --fix` can recover local enforcement when possible and now reports when an extension immediately re-disables itself because the installed build still needs a fix.
- **User attribution no longer appears as root.** Telemetry, MCP servers, and resource catalog entries now attribute activity to the owning macOS user where AgenShield can determine it.
- **Uninstall completes with less delay.** Profile teardown avoids unnecessary privileged wait steps during process cleanup.

_macOS (Apple Silicon / arm64) only._



## v2026.6.2 - 2026-06-28


### New

- **Desktop dashboard is now the main AgenShield interface.** The app adds live system metrics, richer policy views, grouped agent resources, detected MCP servers, and Finder reveal actions for reviewed resources.
- **Remote host recovery support.** AgenShield endpoints can now accept signed emergency-disable commands from AgenShield Cloud, giving admins a remote recovery path if enforcement wedges a host.
- **Calendar-based versioning.** Releases now use `YYYY.M.N`, making it easier to tell when a build shipped and preserving correct upgrade ordering across branches.

### Improved

- **Menubar status reflects actual protection health.** The shield dot is green when endpoint and network enforcement are healthy; pending skill approvals and stopped optional tools are shown in the popover without making the device look degraded.
- **Upgrades are more reliable.** `agenshield upgrade` now stops the privileged daemon cleanly and restarts an already-open dashboard on the updated build, avoiding failed first upgrade attempts and stale frozen windows.
- **Setup and updates now use the desktop app.** The deprecated browser dashboard has been removed; setup opens the menubar dashboard, and upgrades run in the terminal.
- **Diagnostics report the true enforcement posture.** `agenshield doctor` now distinguishes registered extensions from actually enforcing protection, including emergency disable, missing Full Disk Access, network filter outages, and fallback mode.
- **Agent-host performance is lighter.** AgenShield reduces unnecessary discovery, enforcement sweeps, telemetry retries, and stale process tracking, lowering background work during busy agent sessions.
- **Security hardening:** Policy bundles and cloud commands now support trusted signing-key rotation, broader signed policy coverage, authenticated keyring updates, OAuth callback protection, stricter network-policy validation, local policy-bundle signature checks, safer privileged operations, capped proxy responses, bounded caches, and safer handling of process ID reuse.

### Fixed

- **Login-screen freeze protection.** AgenShield now caches repeated code-signing checks and rate-limits fresh attestations during enforcement sweeps, preventing the trust-service storm that could starve macOS login components.
- **Host lockout self-healing.** Near-deadline host enforcement pressure can now temporarily force-allow Apple/system login components while keeping sandboxed agent enforcement active, reducing the chance of a machine needing safe-mode recovery.
- **Network enforcement no longer blocks on an absent or invalid initial policy bundle.** If no valid bundle has ever loaded, AgenShield observes and raises a clear alarm instead of denying traffic; if a previous valid bundle exists, it stays in effect.
- **Monitor-mode network policies behave consistently.** Non-canonical per-rule enforcement values now inherit the bundle mode instead of accidentally hard-blocking traffic intended only for observation.
- **TLS inspection trust works for agents.** The public CA certificate is written with readable permissions and existing overly restrictive copies are healed automatically, so protected agents can trust AgenShield-managed TLS termination.
- **Dashboard live data stays accurate.** Reconnects no longer overlap event streams or reuse rejected tokens, stale metrics no longer appear as live, and policies refresh immediately after cloud sync.
- **Agent resource status is clearer.** Quarantined-skill refresh failures are visible in the menubar, markdown skills are grouped as skills instead of rules, and pending resources remain visible in the right status filters.

_macOS (Apple Silicon / arm64) only._



## v0.11.5 - 2026-06-24


### New

- **Monitor-first network controls:** Admin-managed policy can now roll out additional macOS network inspection safeguards for DNS, QUIC, IP-literal TLS traffic, and SNI-to-IP consistency in stages.

### Improved

- **Security hardening:** AgenShield now requires stronger local proof before issuing admin access, blocks more internal-network escape paths, tightens broker access, fails closed on more TLS inspection errors, and strengthens agent file, command, workspace, and policy-bundle protections.
- **Dashboard accuracy:** The desktop app now shows the active managed policy bundle, rule mode, sync timing, extension health, and host-relevant agent status more accurately.
- **Upgrade reliability:** Upgrades now download and stage the new release before stopping protection, reducing the chance that a failed download leaves the daemon stopped.
- **Workspace visibility:** AgenShield can detect agent resources in newly discovered workspaces without quarantining or changing files unless policy calls for it.
- **Telemetry reliability:** Large security and filesystem events are trimmed to fit cloud ingest limits instead of being dropped, while preserving the key security details.

### Fixed

- **Uninstall works after partial removal:** `npx agenshield uninstall` no longer opens the macOS installer when only leftover artifacts remain. It now removes AgenShield residue directly, including the trusted CA.
- **Install no longer forces sign-in:** `agenshield start` no longer opens the browser or waits on login during install/startup. Users can sign in from the app or CLI when ready.
- **Sessions recover after daemon restarts:** The menubar and desktop app now refresh authentication and reload data after daemon restarts or token expiry instead of showing stale or empty views.
- **Agent and workspace discovery starts more reliably:** The agent-resource monitor no longer blocks daemon startup, and workspace rediscovery now works after policy or profile changes.
- **Activity feed is less noisy:** The desktop activity feed drops low-value system events earlier and pauses hidden-window updates to reduce unnecessary CPU use.

_macOS (Apple Silicon / arm64) only._



## v0.11.4 - 2026-06-18


### Fixed

- **Uninstall cleans up more completely.** `npx agenshield uninstall` now handles partial installs, removes the desktop dashboard and its saved data, and tells you how to clear stale certificate settings from already-running terminal and GUI apps.

_macOS (Apple Silicon / arm64) only._



## v0.11.3 - 2026-06-18

{"message":"Resource not accessible by integration","documentation_url":"https://docs.github.com/rest/commits/commits#list-pull-requests-associated-with-a-commit","status":"403"}


## v0.11.2 - 2026-06-18

{"message":"Resource not accessible by integration","documentation_url":"https://docs.github.com/rest/commits/commits#list-pull-requests-associated-with-a-commit","status":"403"}


_Notes for the next release will appear here when it ships._
