# Vesper

Vesper is a Windows privilege escalation and persistence auditor. It is a single
binary, `vesper.exe`, that runs a set of focused checks against the local host and
reports severity ranked findings, each tagged with MITRE ATT&CK techniques and a
remediation hint, in several formats.

It is built for defenders hardening a machine, for red teamers mapping a foothold,
and for anyone who wants a fast, read only picture of the local attack surface.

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
