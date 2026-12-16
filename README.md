# Vesper

[![Latest release](https://img.shields.io/github/v/release/pwnedl0l/vesper?sort=semver)](https://github.com/pwnedl0l/vesper/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/pwnedl0l/vesper/total)](https://github.com/pwnedl0l/vesper/releases)
[![License](https://img.shields.io/github/license/pwnedl0l/vesper)](https://github.com/pwnedl0l/vesper/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/pwnedl0l/vesper?style=flat)](https://github.com/pwnedl0l/vesper/stargazers)

**A fast WinPEAS alternative for Windows: a single binary local privilege escalation (LPE) scanner, persistence hunter, and BYOVD checker with live ACL write checks and MITRE ATT&CK mapping.**

Vesper is a Windows privilege escalation and persistence auditor. It is a single
binary, `vesper.exe`, that runs a set of focused checks against the local host and
reports severity ranked findings, each tagged with MITRE ATT&CK techniques and a
remediation hint, in several formats.

It is built for defenders hardening a machine, for red teamers mapping a foothold,
and for anyone who wants a fast, read only picture of the local attack surface.

## Sample output

A run prints severity tagged, colorized findings and ends with a risk score and an
A to F grade:

```text
PS> .\vesper.exe --min-severity medium

[::] Running 62 probe(s)...

CRITICAL  spooler: Point and Print lets a standard user install a printer driver
          T1547.012   fix: set RestrictDriverInstallationToAdministrators to 1
HIGH      services: unquoted service path runs a binary a user can replace
          UpdaterService   C:\Program Files\Acme\Updater Service\svc.exe
          T1574.009   confirmed: a standard user can write this image
HIGH      byovd: known vulnerable signed driver present on the host
          RTCore64.sys   T1068
MEDIUM    tokens: process holds SeImpersonatePrivilege, a path to SYSTEM
          T1134.001
MEDIUM    runkeys: logon autostart command resolves to a writable folder
          HKCU Run value Sync   C:\Users\Public\sync.exe   T1547.001

[::] Findings: 5   risk=78/100   grade=D   highest=CRITICAL
```

The same scan as machine readable JSON (`--format json`), ready for a SIEM or a
pipeline:

```json
{
  "tool": "vesper",
  "build": "v1.1.0",
  "host": { "hostname": "WORKSTATION", "user": "WORKSTATION\\user", "os": "windows", "arch": "amd64", "elevated": false },
  "summary": { "total": 5, "highest_severity": "CRITICAL", "risk_score": 78, "grade": "D" },
  "findings": [
    {
      "module": "services",
      "severity": "HIGH",
      "title": "unquoted service path runs a binary a standard user can replace",
      "detail": "UpdaterService image C:\\Program Files\\Acme\\Updater Service\\svc.exe",
      "mitre": ["T1574.009"],
      "remediation": "quote the ImagePath, or tighten the ACL so only administrators can write it",
      "status": "exploitable",
      "fields": { "confirmed": "a standard user can write this image" }
    },
    {
      "module": "byovd",
      "severity": "HIGH",
      "title": "known vulnerable signed driver present on the host",
      "detail": "RTCore64.sys",
      "mitre": ["T1068"],
      "remediation": "remove the driver or block it with the Microsoft vulnerable driver blocklist"
    }
  ]
}
```

## What it does

Vesper answers one question: **if I landed on this machine as a normal user, how
could I become SYSTEM, and how could I stay?** It walks the parts of Windows that
local privilege escalation and persistence rely on and reports what it finds:

* Services with unquoted image paths or binaries an unprivileged user can replace.
* Known vulnerable signed drivers present on the host (the BYOVD attack surface).
* Processes holding privileges that lead to SYSTEM, such as impersonation, debug,
  backup, and driver load.
* Autostart, scheduled task, COM, and logon hooks that point at writable locations.
* Credential leftovers such as autologon secrets, Group Policy Preferences
  passwords, and unattend files.
* Hardening posture: Defender, UAC, LSA protection, SMB, WinRM, PowerShell logging,
  the firewall, and the print spooler.

Where a weakness depends on being able to write somewhere, Vesper does not stop at
the path name. It performs a live access check against the real ACL and marks the
finding **exploitable** only when the current user can actually write the target.

## Download

Grab `vesper.exe` from the [latest release](https://github.com/pwnedl0l/vesper/releases/latest).
There is nothing to install and no runtime to add.

On first download Chrome and Windows SmartScreen may show an unknown publisher
notice, because the binary is not yet signed with a code signing certificate. It
is not a detection. Verify the file against `SHA256SUMS.txt` (below), then choose
**More info** and **Run anyway**.

## Running it

Vesper is a command line tool. Open a terminal, ideally **PowerShell as
Administrator** for full visibility, and run it there:

```powershell
.\vesper.exe
```

If you double click the file in Explorer instead, Vesper notices it owns the
console window, keeps it open, and waits for you to press Enter, so the report does
not vanish before you can read it.

Common invocations:

```powershell
.\vesper.exe                         # run every check, console output
.\vesper.exe --services --tokens     # run only the named checks
.\vesper.exe --only-exploitable      # show only findings confirmed writable
.\vesper.exe --help                  # full flag reference
```

Write a shareable report you can open in a browser:

```powershell
.\vesper.exe --format html --output vesper-report.html
```

Write a remediation plan:

```powershell
.\vesper.exe --fix-script remediate.ps1
```

## Findings and severity

Every finding is ranked `INFO`, `LOW`, `MEDIUM`, `HIGH`, or `CRITICAL`, tagged with
MITRE ATT&CK techniques, and carries a remediation hint. Each run ends with a per
severity summary plus a risk score from 0 to 100 and a grade from A to F. Reports
also record whether the scan ran elevated, since a scan that is not elevated has
limited visibility into other processes' tokens and protected keys.

Useful flags:

* `--only-exploitable` shows only findings confirmed writable or plantable.
* `--min-severity <level>` hides anything below the given level.
* `--fail-on <level>` exits non zero when any finding reaches that level, for CI.
* `--fix-script <file>` writes a safe, advisory PowerShell remediation plan.
* `--format <console|json|sarif|markdown|html|csv>` selects the output format.
* `--check-update` compares your build with the latest release.

Run `.\vesper.exe --help` for the full list, or `.\vesper.exe --explain <check>`
for any check's ATT&CK mapping and remediation.

## Output formats

Status output goes to stderr so the chosen format on stdout stays clean and
pipeable. Console (the default) is severity tagged and colorized. JSON, SARIF
2.1.0, Markdown, HTML, and CSV are all available through `--format`.

```powershell
.\vesper.exe --format html --output report.html
.\vesper.exe --format sarif --output vesper.sarif
```

## Verifying your download

Every release publishes `SHA256SUMS.txt`. Confirm your download matches before you
run it:

```powershell
(Get-FileHash .\vesper.exe -Algorithm SHA256).Hash
```

Compare the printed hash to the entry in `SHA256SUMS.txt`.

## Safety

Vesper performs read only local enumeration of the registry, services, tokens,
processes, and files, plus write access probes that open and immediately close a
handle without writing. It does not modify the system, send any data off the host,
or require network access except for the optional `--check-update` call.
