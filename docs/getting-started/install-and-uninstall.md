---
title: Installing and Uninstalling AgenShield
sidebarTitle: Install and Uninstall
icon: download
description: How AgenShield is installed, enrolled, laid out on disk, started at boot, and fully removed.
---

<img
  src="../images/page-heroes/getting-started-install-and-uninstall.png"
  alt="Install and Uninstall cover — as cleanly removed as installed."
  noZoom
/>

How AgenShield is installed and enrolled on a Mac, what the install puts on
disk, and how to remove it completely.

<Note>
  Setting up one Mac for the first time? Follow the
  [Quickstart](../getting-started/quickstart.md) instead — it covers install, the
  macOS approvals, and confirming the Mac is healthy, in order. Deploying to a
  fleet? Use the [MDM guide](../deployment/mdm/macos/overview.mdx).
</Note>

Installing does **not** enforce anything on its own. It enrolls the Mac and
starts the service; enforcement begins once the macOS approvals are granted and
your organization's policy arrives. See [How AgenShield works](../how-it-works.mdx).

## Installation

AgenShield ships as the signed `AgenShield.app` bundle plus the `agenshield`
command-line tool, packaged as a signed, Apple-notarized macOS `.pkg`. See
[What gets installed](../components.mdx) for what each part is responsible for. The `.pkg` is published as a **GitHub Release
asset** on [`agen-co/agenshield`](https://github.com/agen-co/agenshield). The
`agenshield` npm package is a thin wrapper that bootstraps the installer from
that release — no large binaries ship through npm.

### Campaign install

A security admin creates a deployment **campaign** in the
[Frontegg Portal](https://portal.frontegg.com), on the **Devices** page
(`https://portal.frontegg.com/<environment>/agen/shielded/devices`). The
campaign produces an install URL that carries an enrollment token. The endpoint
user runs:

```bash
curl -fsSL '<CAMPAIGN_INSTALL_URL>' | bash
```

The campaign-served installer script does the following:

1. Detects the platform and architecture. macOS builds are **Apple silicon
   only** — on an Intel Mac the script stops with a clear message rather than
   installing something that cannot run.
2. Resolves the latest version from the `agen-co/agenshield` GitHub Releases API
   (or honors `--version`), then downloads the signed
   `AgenShield-<version>-arm64.pkg` from that release.
3. Stages the enrollment token for the installer, so the package can enroll the
   Mac without anyone typing anything in. On a Mac that already has an
   AgenShield profile carrying a campaign token, who runs the command decides:
   a person at a terminal gets the command's campaign, and your MDM gets the
   profile's. See
   [Which campaign the Mac joins](../deployment/mdm/macos/choose-a-route.mdx#which-campaign-the-mac-joins).
4. Runs `sudo installer -pkg <pkg> -target /`. In an interactive terminal the
   install then hands off to a guided stepper that walks the three System
   Settings approvals — security extension, Full Disk Access, and network
   filtering. Each step advances the moment the approval is detected (press
   Enter to re-check immediately), and it closes by confirming protection is
   active. Non-interactive runs — and runs with `AGENSHIELD_INSTALL_HEADLESS=1`
   set — skip the stepper and log to `/var/log/agenshield/install.log`.

The campaign install does **not** require — or prompt for — a user login. The
Mac is enrolled as a **device** and enforces the policy it receives without
anyone being signed in, so an unattended or overnight rollout works. The person
using the Mac signs in **later from the AgenShield menubar**, or with
`agenshield login`, to attach their account — that is what enables rules scoped
to their team, role, or group.

#### Running it unattended

A fleet deployment runs the same installer through the install script in your
campaign's MDM guide in the Frontegg Portal. The script downloads the whole
installer before running it, so a failed download fails the MDM job instead of
reporting success. If you are rolling out to managed Macs, start at
[MDM on macOS](../deployment/mdm/macos/overview.mdx): it covers the profile you push
alongside it. What follows is the mechanism.

MDM script runners execute it directly, such as Intune shell scripts or
JumpCloud commands. Run it as `root`, which is what those runners do by default.
It detects that no terminal is attached, works out which signed-in user the Mac
belongs to, installs for that user, and hands the files back to them. No
wrapper is required.

It exits `0` once AgenShield is installed, **whether the Mac has enrolled or
its enrollment is still pending**, and non-zero when the install fails or your
organization refuses the enrollment. Confirm enrollment in the Frontegg Portal
or with `agenshield status`. The full table is on
[Choose how to install](../deployment/mdm/macos/choose-a-route.mdx#what-its-result-means).

These variables tune that. All are optional; a normal rollout sets none.

| Variable                      | Default            | What it does                                                                                                                                                                                                                                                                                                             |
| ----------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `AGENSHIELD_TARGET_USER`      | the signed-in user | Names the account to install for, when the Mac has several and inference would be a guess                                                                                                                                                                                                                                |
| `AGENSHIELD_INSTALL_HEADLESS` | auto-detected      | `1` forces unattended mode instead of letting the installer detect it                                                                                                                                                                                                                                                    |
| `AGENSHIELD_INSTALL_NO_START` | unset              | `1` skips the installer's own start step. On macOS the service still starts at the next boot, and on a package install the package has already started it — see the note below                                                                                                                                           |
| `AGENSHIELD_INSTALL_SILENT`   | unset              | `1` (or `bash -s -- --silent`) installs, enrolls and starts everything without opening the AgenShield app window. The menu bar icon still appears. The Frontegg Portal's **Silent install** switch gives this command                                                                                                    |
| `AGENSHIELD_ENROLL_FROM`      | who runs it        | On a Mac whose AgenShield profile carries a campaign token: `campaign` enrolls it in this command's campaign, `profile` leaves the profile's campaign in charge. Unset, a person at a terminal gets this command's campaign and an MDM run gets the profile's. Any other value stops the install before anything changes |
| `AGENSHIELD_CLIENT_BETA`      | unset              | `true` installs from the beta channel                                                                                                                                                                                                                                                                                    |
| `AGENSHIELD_CLIENT_ALPHA`     | unset              | `true` installs from the alpha channel. Outranks the beta setting                                                                                                                                                                                                                                                        |
| `AGENSHIELD_PORT`             | `5200`             | The local port the health check probes                                                                                                                                                                                                                                                                                   |

Set them at the top of the install script from your campaign's MDM guide:

```bash
#!/bin/bash
export AGENSHIELD_TARGET_USER='jdoe'
script="$(curl -fsSL '<CAMPAIGN_INSTALL_URL>')" || exit
printf '%s\n' "$script" | bash
```

<Note>
  **On `AGENSHIELD_INSTALL_NO_START`.** It stops the installer from starting the
  service itself. It does **not** hold the service back until you say so: the
  background service is registered to start at boot, so on the next restart it
  comes up regardless. And when the installer used the signed package — which it
  does on any Mac that can reach the download — the package starts the service
  itself, so the setting only skips the script's follow-up start step (its
  self-check and sign-in check). Use it when you do not want a service starting
  mid-provisioning; do not rely on it to keep a Mac unprotected until a later
  step.
</Note>

A script cannot grant the extension approvals or Full Disk Access — Apple accepts
those only from an MDM. Push your organization's configuration profiles alongside
the command, or somebody approves the extensions on each Mac by hand. See
[The AgenShield profiles](../deployment/mdm/macos/profile.mdx).

### Manual install

```bash
npx agenshield install --cloud-url <CLOUD_URL> --token <TOKEN>
agenshield start
agenshield login   # optional — or sign in later from the AgenShield menubar
```

`npx agenshield install` bootstraps a self-managed installation. On macOS it
downloads the signed `.pkg` from the `agen-co/agenshield` GitHub Release and runs
it. Given a backend URL and token, it enrolls the Mac exactly as the campaign
install does. That includes
[which campaign the Mac joins](../deployment/mdm/macos/choose-a-route.mdx#which-campaign-the-mac-joins)
when an AgenShield profile on it carries a campaign token: a run with no
terminal, such as an SSH command or a configuration-management tool, leaves
enrollment to the profile, even with `--token`. Set
`AGENSHIELD_ENROLL_FROM=campaign` on such a run to enroll the Mac with this
token instead.

### Windows

A security admin creates a deployment **campaign** in the
[Frontegg Portal](https://portal.frontegg.com) the same way as for macOS. The
campaign produces an install link; on Windows, run it from a PowerShell window:

```powershell
irm '<CAMPAIGN_INSTALL_URL>' | iex
```

If the window is not already elevated, the install script requests
administrator approval itself (a standard Windows permission prompt) before
continuing — you do not need to right-click "Run as administrator" first.

The script:

1. Checks that the machine is 64-bit Windows — AgenShield for Windows does not
   yet support 32-bit or ARM devices, and the script stops with a clear
   message on those rather than installing something that cannot run.
2. Resolves the latest version for your organization's release channel (or a
   pinned version), downloads the installer package, and verifies it against
   AgenShield's release records before installing anything.
3. Stages your organization's enrollment token so the installer can enroll the
   device without anyone typing anything in — including on a machine with no
   one signed in yet.
4. Installs silently, which registers AgenShield as a Windows service (so it
   starts automatically at boot) and installs the tray app.

As with macOS, **no user login is required for protection to start.** The
device is enrolled and begins enforcing your organization's policy
immediately; signing in later (from the tray app) only adds rules scoped to
your user, team, or group.

Windows may show a publisher warning the first time you run the installer,
and an unattended install that passes the enrollment token directly on the
install command can fail to enroll on some non-English Windows editions — see
[Windows install warnings](../troubleshoot/windows-install-warnings.mdx) if you hit
either.

### What a macOS install does

For either macOS entry point above (campaign or manual install), installation
performs these steps:

1. **Downloads the signed software.** The app bundle and command-line tool, all
   code-signed and Apple-notarized.

2. **Enrolls the Mac with your organization.** The device generates its own
   cryptographic identity locally and registers against your organization's
   AgenShield backend using the enrollment token from the install link. The
   private half of that identity never leaves the machine, and every later
   request is signed with it rather than with a shared secret or bearer token.

3. **Installs the app and its extensions.** `/Applications/AgenShield.app` is
   installed; launching it activates the two system extensions. See
   [What gets installed](../components.mdx) for what each is responsible for.

4. **Starts the background service.** The service is registered to run at boot,
   and a per-user item starts the menubar app at login. The service begins
   syncing your organization's policy immediately.

**No user login is required for protection to start.** The Mac is enrolled as a
device and enforces the policy it receives; signing in later only adds rules
scoped to your user, team, or group.

Afterwards, `agenshield status --install` reports what is installed, which
components are active, and whether the Mac is enrolled.

### What a Windows install does

The Windows installer performs these steps, whether run from the install link
or the installer package directly:

1. **Verifies the installer.** Its checksum is checked against AgenShield's
   release records before anything is installed.

2. **Enrolls the device with your organization — if enrollment data is
   available.** A token can reach the installer three ways: the install
   script's staged handoff (the campaign install above), a Group Policy or
   Intune-managed push, or a token passed directly on the installer's command
   line. Whichever supplies it, the device generates its own cryptographic
   identity locally and registers with that token — the same model as macOS,
   so no shared secret or bearer token is used for later requests.

   Running the installer package directly, with none of those three sources
   present, installs the software but leaves the device **unenrolled**: the
   background service runs, but no organization policy has been pulled and
   nothing is protected until enrollment completes — either by supplying a
   token afterward, or automatically once a managed policy push arrives. See
   [Windows install warnings](../troubleshoot/windows-install-warnings.mdx) if an
   unattended install did not enroll.

3. **Installs the background service and the tray app.** The service is
   registered to start automatically at boot. Once the device is enrolled, it
   syncs your organization's policy and enforces your organization's network
   policy; the tray app gives the signed-in user status and controls.

**No user login is required for protection to start.** Once enrolled, the
device enforces the policy it receives immediately; signing in later (from
the tray app) only adds rules scoped to your user, team, or group.

Enrollment state and policy for a Windows install live under
`%ProgramData%\AgenShield\` — the Windows analog of `/opt/agenshield/config/`
on macOS. Both the installer and the background service harden this
directory to administrators only, and the background service independently
verifies that hardening at every startup; enrollment refuses to read the
staged enrollment data here until that verification passes.

### Key files and locations

| Path                                                     | Purpose                                                     |
| -------------------------------------------------------- | ----------------------------------------------------------- |
| `/Applications/AgenShield.app`                           | The app, dashboard, and both system extensions              |
| `/Library/AgenShield/`                                   | The background service and command-line tool                |
| `/opt/agenshield/config/`                                | Your organization's policy (administrator-only, root-owned) |
| `/Library/LaunchDaemons/com.frontegg.AgenShield.*.plist` | Service registration                                        |
| `/etc/agenshield/`                                       | Additional protection configuration (administrator-only)    |
| `~/.agenshield/`                                         | Per-user settings, credentials, and local activity store    |
| `/var/log/agenshield/`                                   | Service logs                                                |

<Warning>
  `~/.agenshield/` holds this device's enrollment credentials. It is created with
  owner-only permissions — do not loosen them, copy it between machines, or check
  it into a repository.
</Warning>

### What you see during an update (macOS)

An update replaces the network extension and restarts the background service,
so connections that are open at that moment can drop briefly. AgenShield tells
the signed-in user with **one notification that updates itself** instead of
stacking a new one for each step:

| When                                                                         | Notification                                                                                  |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| One minute before an update your organization sends from the Frontegg Portal | **AgenShield will update in 60 seconds** — the version, and that the network may drop briefly |
| The update begins                                                            | **Updating AgenShield** — the version, and that the network may drop briefly                  |
| The update finished                                                          | **AgenShield updated** — the installed version                                                |
| The update did not complete                                                  | **AgenShield update didn't finish**                                                           |

An update that someone starts on the Mac — from the menu bar, the dashboard, or
by running the installer — skips the one-minute warning. When nobody is signed
in, the update runs at once and the result is shown at the next sign-in within a
day. The
notifications follow the user's Focus and notification settings for
AgenShield.

## Uninstallation

The preferred path is the CLI's own `uninstall` command; a campaign-served
`uninstall.sh` and a manual fallback exist for when the binary is missing or
damaged.

### CLI-driven teardown (preferred)

```bash
agenshield uninstall        # add --yes for scripted, non-interactive runs
```

No `sudo` needed — the command asks for your administrator password itself.
Run it from Terminal or another standalone terminal. Inside an AI agent session,
including the built-in terminal of an AI code editor, AgenShield refuses
`uninstall` and the other commands that change or stop protection. Depending on
where the refusal happens, either the command stops with an error in that
terminal, or the security extension blocks it before it starts and the
notification **AgenShield blocked a command** names the command and the session.
Either way, run the command again from a standalone terminal.

`agenshield uninstall` performs a complete, ordered removal: it stops
enforcement, removes the services and configuration AgenShield created and the
separate accounts it ran your agents under, deactivates the system extensions,
removes the AgenShield certificate from the system trust store, and forgets the
installer receipts.

On macOS it does not undo, by itself, the changes protecting an agent made
outside AgenShield's own files, such as a command AgenShield placed in front of
an agent CLI, a block it added to a shell startup file, or the access it gave to
your project folders. At the end it lists each of these as
`restore <agent> settings manually: …`, so you can restore them by hand.

Apps that were already open during uninstall (terminals, IDEs) still point at
`~/.agenshield/ca-bundle.pem` until you restart them. So that they keep working
over HTTPS, uninstall leaves that one file in place with the AgenShield
certificate removed; the other trusted roots it held, including any your
organization deploys, stay. Apps opened afterwards do not use it. Delete it once
you have restarted those apps.

To also purge stale extension versions that macOS has marked "waiting to
uninstall on reboot":

```bash
agenshield doctor --cleanup-extensions
```

macOS usually refuses this while System Integrity Protection is on. Restarting
the Mac always clears them — see
[AgenShield recommends restarting your Mac](../troubleshoot/restart-recommended.mdx).

### Campaign-served uninstall.sh

If AgenShield was installed from a campaign URL, it can be removed the same way:

```bash
curl -fsSL '<CAMPAIGN_URL>/uninstall.sh' | bash
```

Run by a person, it asks for your password once. It runs the `agenshield
uninstall --force` command and then the manual cleanup below as a
belt-and-suspenders step, so it still completes if the command line tool has
been partially removed.

#### Unattended, through your MDM

Your MDM runs the uninstall script from the **Uninstall** section of your
campaign's MDM guide in the Frontegg Portal, as a script that runs as **root**:

```bash
#!/bin/bash
script="$(curl -fsSL '<CAMPAIGN_URL>/uninstall.sh')" || exit
printf '%s\n' "$script" | bash
```

It downloads the whole uninstall script before running it, so a failed download
is reported as a failure, never as a success. It needs nobody at the Mac and
asks nothing: it finds the signed-in user itself (or, with nobody signed in, the
account AgenShield was installed for) and removes that account's AgenShield
files too.

Its exit code tells your MDM how it went:

| Exit code | Meaning                                                                                                                                                                                       |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0`       | AgenShield is removed                                                                                                                                                                         |
| `2`       | AgenShield is removed, but macOS keeps one of its system extensions, switched off. It goes when you remove the AgenShield configuration profiles, or, on a Mac without them, when it restarts |
| `3`       | Refused: nothing was changed. The output names the reason; fix it and run the script again                                                                                                    |
| `1`       | The removal did not finish. Run it again                                                                                                                                                      |
| Any other | The script could not be downloaded, so nothing was changed. Check the Mac's network and proxy, then run it again                                                                              |

A failed download exits with curl's own code. Curl only rarely uses `1`, `2` or `3` (an unsupported protocol, a
failure to start, or a malformed address), so if your MDM reports one of them and its log shows no AgenShield
output, the script never ran.

An MDM that runs scripts around the package can run the MDM kit's uninstall script instead, which reads the same
result: see [Lifecycle scripts](../deployment/mdm/macos/lifecycle-scripts.mdx#uninstall).

Uninstalling never removes a profile your MDM installed, and the root
certificate that profile delivers stays trusted until the profile is removed.

#### On a Mac your MDM manages

With the AgenShield profiles installed, AgenShield's security extension and
network extension are locked: nobody can turn them off in System Settings, and
macOS asks for an administrator password before an uninstall may remove them.
Removing the profiles switches them off and removes them without asking anyone.
So the order depends on the version:

- **Later than `2026.11.2`:** either order. The Frontegg Portal shows: stop
  the install assignment, run the uninstall, then remove both profiles. An
  uninstall while the profiles are installed leaves the extensions and the app
  on the Mac, switched off, and they go when the profiles go (exit `2` above).
- **`2026.11.2` or earlier:** remove the AgenShield configuration profiles
  **first**, then run the uninstall. Update AgenShield before you remove the
  profiles if you can, or the signed-in user may be asked to approve AgenShield
  again.

Your MDM's page shows how:
[Remove AgenShield](../deployment/mdm/macos/lifecycle-scripts.mdx#remove-agenshield).

### Manual fallback

A last resort, not a routine path — use it only when the `agenshield` binary is
missing or broken. On macOS, `npx agenshield uninstall` performs these steps
**automatically** when the binary is gone but files remain (it removes them
directly instead of bootstrapping the installer). Open the steps below only if
that also fails.

<AccordionGroup>
  <Accordion title="Manual removal steps — advanced, run in order">
    **Stop running services:**

    ```bash
    sudo launchctl bootout system/com.frontegg.AgenShield.daemon 2>/dev/null || true
    sudo launchctl bootout system/com.frontegg.AgenShield.privilege-helper 2>/dev/null || true
    launchctl bootout "gui/$(id -u)/com.frontegg.AgenShield.menubar" 2>/dev/null || true
    ```

    **Deactivate the system extensions** (the signed app bundle is what
    deactivates the extensions it activated):

    ```bash
    sudo /Applications/AgenShield.app/Contents/MacOS/AgenShield --uninstall-all 2>/dev/null || true
    ```

    **Remove the CA trust and the CA environment variables.** A leftover AgenShield root in
    the System keychain is a security risk, and the CA variables AgenShield set point at
    files that are about to be deleted. Left behind, they break HTTPS for curl, git,
    Python and Node in every app you open afterwards:

    ```bash
    # Delete every AgenShield root from the System keychain by SHA-1 — the CN
    # varies ("AgenShield CA", "AgenShield Dev CA", "AgenShield MITM CA (…)"), so a
    # fixed -c name misses variants. This mirrors what `agenshield uninstall` does.
    security find-certificate -a -Z -c "AgenShield" /Library/Keychains/System.keychain 2>/dev/null \
      | awk '/^SHA-1/ {print $3}' \
      | while read -r SHA; do sudo security delete-certificate -Z "$SHA" /Library/Keychains/System.keychain 2>/dev/null || true; done

    # Drop the node-ca-trust LaunchAgent and clear every CA variable that points into ~/.agenshield.
    launchctl bootout "gui/$(id -u)/com.frontegg.AgenShield.node-ca-trust" 2>/dev/null || true
    for KEY in NODE_EXTRA_CA_CERTS SSL_CERT_FILE REQUESTS_CA_BUNDLE CARGO_HTTP_CAINFO GIT_SSL_CAINFO; do
      case "$(launchctl getenv "$KEY")" in */.agenshield/*) launchctl unsetenv "$KEY" ;; esac
    done
    ```

    `launchctl unsetenv` only affects new launches — fully quit and reopen your
    terminal and GUI apps (Cursor, VS Code, JetBrains IDEs, Claude Desktop) so they drop
    the stale values, or run
    `unset NODE_EXTRA_CA_CERTS SSL_CERT_FILE REQUESTS_CA_BUNDLE CARGO_HTTP_CAINFO GIT_SSL_CAINFO`
    in any open shell.

    **Remove plists and directories:**

    ```bash
    sudo rm -f /Library/LaunchDaemons/com.frontegg.AgenShield.*.plist
    rm -f ~/Library/LaunchAgents/com.frontegg.AgenShield.*.plist

    sudo rm -rf /Library/AgenShield \
                /opt/agenshield \
                /Applications/AgenShield.app \
                /etc/agenshield
    sudo rm -f /usr/local/bin/agenshield
    ```

    **Remove user state.** When installed via `.pkg`, the background service runs as root and
    its files in `~/.agenshield/` are root-owned, so `sudo` is required:

    ```bash
    sudo rm -rf ~/.agenshield
    ```

    If you cannot restart your open apps right away, give them a CA bundle that
    holds only the macOS public roots, so they keep working over HTTPS:

    ```bash
    mkdir ~/.agenshield && cp /etc/ssl/cert.pem ~/.agenshield/ca-bundle.pem
    ```

    **Forget pkg receipts:**

    ```bash
    for RECEIPT in com.frontegg.agenshield.core \
                   com.frontegg.agenshield.app \
                   com.frontegg.agenshield.bootstrap; do
      sudo pkgutil --forget "$RECEIPT" 2>/dev/null || true
    done
    ```

  </Accordion>
</AccordionGroup>

### Verify a clean removal

```bash
systemextensionsctl list | grep frontegg        # should be empty (may need reboot)
pkgutil --pkgs | grep frontegg                  # should be empty
ls /Library/AgenShield /opt/agenshield /Applications/AgenShield.app 2>/dev/null
ls ~/.agenshield 2>/dev/null                    # nothing, or only ca-bundle.pem (public roots)
sudo security find-certificate -c "AgenShield CA" /Library/Keychains/System.keychain 2>/dev/null
# ^ should print nothing (no AgenShield root left in the trust store). A root
#   your MDM profile delivers stays until you remove that profile.
```

macOS finalizes the removal of system extensions on the next reboot — until
then they may show `[terminated waiting to uninstall on reboot]`.

### Troubleshooting

- **`Operation not permitted` on `launchctl bootout`** — run with `sudo`; if it
  still fails, the service was already unloaded, so proceed.
- **Extension still shows `[activated enabled]`** — the app bundle's
  `--uninstall-all` failed (the app may already be gone). Reinstall the app and
  re-run the CLI uninstall, or run
  `sudo systemextensionsctl uninstall 3R2X6557U2 com.frontegg.AgenShield.es-extension`
  (and `.network-extension`) with developer mode enabled.
- **`~/.agenshield` keeps being recreated** — the background service LaunchDaemon is still
  bootstrapped; confirm the `launchctl bootout` step succeeded (no
  `com.frontegg.AgenShield.daemon` in `sudo launchctl list`).

### Windows uninstall

<Note>
  Earlier Windows releases, up to and including the current beta, stop
  `agenshield uninstall` at once with a `sudo` error and remove nothing. Use the
  campaign's uninstall command or Apps & features on those versions. The full
  Windows removal described here is in the release after 2026.11.0.
</Note>

#### `agenshield uninstall` (preferred)

Open PowerShell or Terminal with **Run as administrator**, then run:

```powershell
agenshield uninstall        # add --yes for scripted, non-interactive runs
```

Run from a terminal that is not elevated, it stops with
**Run it from an elevated (Administrator) terminal** and changes nothing. From
an elevated terminal it first checks that it can restore the agent CLIs of the
user signed in to the device. That user is identified by their Windows account,
not by their user name, so a name with spaces or longer than 20 characters is
found correctly. If the check fails, for example because the AgenShield
installation cannot read that user's agent setup, or because a user is signed
in but cannot be identified (their profile cannot be read), the command stops
before signing the device out: nothing is changed, the device stays in your
organization, and the message names the problem and how to recover. Otherwise
it removes AgenShield in this order:

1. Signs the device out of your organization.
2. Removes protection from your agents and restores your agent CLIs.
3. Uninstalls the AgenShield package — the same removal Apps & features runs —
   which stops the background service, removes the security driver, and then
   removes what AgenShield added to every user profile on the device, signed in
   or not: the `%LOCALAPPDATA%\AgenShield` and `%APPDATA%\AgenShield` folders,
   and the certificate settings AgenShield wrote into the `env` block of Claude
   Code's `~/.claude/settings.json`. A setting is removed only when it holds the
   value AgenShield wrote:
   - `NODE_EXTRA_CA_CERTS` when it points at AgenShield's certificate copy in
     that profile, `%LOCALAPPDATA%\AgenShield\certs\mitm-ca.pem`;
   - `CLAUDE_CODE_CERT_STORE` when it is `bundled,system`;
   - `CLAUDE_CODE_CLIENT_CERT`, `CLAUDE_CODE_CLIENT_KEY` and
     `CLAUDE_CODE_CLIENT_KEY_PASSPHRASE` when they equal the device-wide
     (system) environment variables of the same name, which AgenShield passed
     through. A variable set only in a user's own environment does not count.

   Any other value, such as your own corporate certificate, is kept, and the
   command names the profile so you can check it. Other Claude Code settings are
   kept. A profile item it reaches only through a link to another location (a
   junction or symbolic link), or a settings file that is not valid JSON, is
   left as it is; the command names that profile, says why, and says what to
   delete by hand. Newer settings saves are never overwritten: a file being
   edited may be left in use, and the command names the profile. Any settings
   copies it could not delete are named too. A backup of the original settings
   is kept for you to compare or restore before deleting it by hand.

   When Folder Redirection or a similar policy moves a signed-in user's
   `AppData` or `LocalAppData` folder, the folder is cleaned where it actually
   is, and at its default location too: on another local drive only when that
   user owns it, never solely because the Administrators group owns it.
   Windows and machine-program folders and other users' profiles are never
   deleted through a redirected user setting. A folder left on a network share,
   or owned by another account, is named so you can delete it by hand if it is
   AgenShield's. For signed-out users, or when the folder's real location
   cannot be determined, only the default `AppData` locations are checked.
   The command says so once: where `AppData` is redirected, delete those
   users' redirected `AgenShield` folders by hand, or have them run the
   uninstall command themselves.

4. Removes the leftover folders (`C:\Program Files\AgenShield`,
   `C:\ProgramData\AgenShield`, and AgenShield's system-account state) and the
   local accounts AgenShield created.
5. Lists each user profile it cleaned, or left and why. Run as yourself, it
   then checks your own profile once more.
6. Lists anything it could not remove under **Still present:**.

Users who are signed out keep their agent commands working: the package restores
each profile's agent CLIs and its `PATH` too, signed in or not. Releases up to
and including `2026.11.2-beta.16153937` could not do this for a signed-out user
with a routed agent: the removal then failed and Windows Installer put
AgenShield back.

Steps 3 and 4 run as a one-time Windows scheduled task, so the terminal window
may close while the package is removed: removal continues and writes its
outcome to a result file under
`C:\Windows\System32\config\systemprofile\AppData\Local\AgenShieldUninstall\`,
readable only by administrators. The command prints that file's path before
the package is removed. Removal needs the AgenShield installation's own files:
if they are missing or damaged, or removal does not start within two minutes,
nothing is removed. The command then prints the package's `msiexec /x` command
as a suggestion; on a damaged installation use Apps & features (below) or
contact support.

If it reports **restart Windows to finish** (Windows Installer exit code
`3010`), restart to complete the removal.

If a step after the sign-out fails, the command exits with code `1`, and its
last message (with `--json`, a failure line) says whether the device was
already signed out of your organization.

If it reports that the AgenShield certificate is still trusted, run the
campaign's Windows uninstall command (below) to remove it.

#### The campaign's Windows uninstall command

The [campaign](../deployment/campaigns.mdx) detail view in the Frontegg Portal also
offers a Windows **Uninstall command**. Paste it into a **new PowerShell window
of its own**: the command ends by closing the window it runs in, with the
command's exit code. It asks for administrator approval itself if the window is
not already elevated. See
[Install Campaigns](../deployment/campaigns.mdx#the-windows-uninstall-command) for
what it reports.

#### Apps & features or `msiexec /x`

Removing AgenShield from **Settings → Apps → Installed apps**, or with
`msiexec /x`, also works, but:

- it does **not** sign the device out of your organization — revoke the device
  in the Frontegg Portal afterwards (see [Enrolled devices](../deployment/devices.mdx));
- it can leave `C:\ProgramData\AgenShield` and the local accounts AgenShield
  created behind. Run `agenshield uninstall` first when you can. It does remove
  the certificate settings and AgenShield folders from user profiles, as above;
  what it leaves is recorded only in the Windows Installer log.

Restart if Windows Installer reports exit code `3010`.

#### After removal

- **Cloud sign-out failed, or the device still appears** in the Frontegg
  Portal — revoke it there.
- **Policy delivered by MDM or Group Policy is kept.** Uninstall does not
  touch it; remove the assignment from your management tool.

#### Verify a clean removal (Windows)

In PowerShell:

```powershell
Get-Service AgenShield                       # should return nothing (an error)
fltmc filters | Select-String AgenShield     # should print nothing
Test-Path 'C:\Program Files\AgenShield','C:\ProgramData\AgenShield'   # False, False
```

Then confirm there is no AgenShield entry in **Settings → Apps → Installed
apps**, and that the device is gone from the **Devices** page of the Frontegg
Portal.

### Related commands

- `agenshield install` — installs or repairs a self-managed installation.
- `agenshield activate` — walks through the three macOS approvals.
- `agenshield status` — confirms what is running after either operation.
- `agenshield doctor --cleanup-extensions` — purges stale system extensions.
- `agenshield uninstall` — the authoritative removal path.

Full list: [CLI reference](../reference/cli.md).

## Next

After installing, grant the [three macOS approvals](../components.mdx) and confirm
the Mac is healthy — see the [Quickstart](../getting-started/quickstart.md). For a
fleet, follow the [rollout playbook](../deployment/rollout-playbook.mdx).
