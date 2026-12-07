# CLAUDE.md

## Repository Overview

Public fork of [atlantsecurity/windows-hardening-scripts](https://github.com/atlantsecurity/windows-hardening-scripts) containing Windows security hardening batch scripts, Google Chrome registry policies, and a `hosts` blocklist snapshot.

- **Remote `origin`:** `https://github.com/svetlyobg/windows-hardening-scripts.git`
- **Remote `upstream`:** `https://github.com/atlantsecurity/windows-hardening-scripts.git`
- **License:** GNU General Public License v3.0 (`LICENSE`). Inherited from upstream — keep GPLv3 and preserve upstream attribution.

## Files

- `aws-workspaces-windows-hardening.cmd` — Hardening script tailored for AWS WorkSpaces (Windows).
- `chrome.reg` — Standalone Registry file applying Google Chrome security/privacy policies and uBlock Origin force-install.
- `hosts` — Snapshot of [StevenBlack/hosts](https://github.com/StevenBlack/hosts) (2021-01-17, 58,866 unique domains).
- `Windows-10-Hardening-script.cmd` — Hardening script for Windows 10 (OS, Defender/ASR, Office, Edge/Chrome, Adobe Reader DC, privacy, UWP app removal, logging).
- `windows-server-2019-hardening-script.cmd` — DISA STIG-aligned hardening script for Windows Server 2019.
- `windows-hardening-scripts.png` — Banner image referenced in `README.md`.

## Safety & Testing

- **Never run the `.cmd` scripts or import `chrome.reg` on the host machine.** They make broad, system-wide registry, firewall, file-association, service, and Appx changes with no automated rollback.
- Only test changes inside disposable VMs with snapshots / System Restore points.
- Never commit personal data, client hostnames, passwords, or generated logs/XML files (see `.gitignore`).

## Documentation & Git Conventions

- `README.md` is bilingual (`[Български](#български) · [English](#english)`); keep both sections synchronized and document only behavior verified in the files.
- Keep the file tree in `README.md` sorted alphabetically at every level; ask before adding or altering the tree structure.
- Use the local GitHub no-reply address (`git config user.email`) for commits in this public repo; do not modify global Git config.
