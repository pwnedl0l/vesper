# Vesper

Vesper is a fast, single binary Windows auditor that enumerates local privilege escalation and persistence surface on the host it runs on and reports severity ranked, MITRE ATT&CK mapped findings.

It is read only. It inspects the registry, services, drivers, scheduled tasks, tokens, named pipes and a handful of on disk locations, and it never modifies the system.

## Download

Grab the latest build from the [Releases page](https://github.com/pwnedl0l/vesper/releases/latest):

| File | For |
| --- | --- |
| `vesper.exe` | Intel / AMD 64 bit Windows (most machines) |
| `vesper-arm64.exe` | ARM64 Windows |
| `SHA256SUMS.txt` | checksums to verify your download |

Verify the file before running it:

```cmd
certutil -hashfile vesper.exe SHA256
```

Compare the printed hash against the matching line in `SHA256SUMS.txt`.

## Usage

```cmd
vesper.exe                       :: run every probe, console output
vesper.exe --help                :: full option list
vesper.exe --list                :: list all probes
vesper.exe --services --tokens   :: run specific probes
```

Run from an elevated prompt for full visibility; an unelevated run still works but sees less of other processes and protected keys.

### Common options

| Option | Effect |
| --- | --- |
| `--format <fmt>` | `console` (default), `json`, `markdown`, `sarif`, `html`, `csv` |
| `--output <path>` | write the report to a file |
| `--min-severity <lvl>` | drop findings below `info` / `low` / `medium` / `high` / `critical` |
| `--fail-on <lvl>` | exit non zero if any finding reaches a level (CI gate) |
| `--baseline <file.json>` | diff against a prior JSON report and mark new / fixed |
| `--new-only` | with `--baseline`, show only findings new since it |
| `--suppress <file>` | hide accepted findings by id, `module:title`, or module |
| `--config <file>` | load defaults and named probe profiles from JSON |
| `--explain <probe>` | show a probe's ATT&CK mapping and remediation |
| `--checklist` | print the Windows LPE surface research checklist |

```cmd
vesper.exe --min-severity high --fail-on high
vesper.exe --format html --output report.html
vesper.exe --format sarif --output vesper.sarif
```

Status output goes to stderr, so the chosen format on stdout stays clean and pipeable.

## What it checks

Services, drivers, tokens, COM registrations, Run keys, scheduled tasks, Winlogon and IFEO autoruns, PATH planting, the AlwaysInstallElevated policy, UAC and token policy, LSA and credential protection, autologon secrets, firewall and RDP exposure, named pipes, Group Policy Preference passwords, WSUS over plain HTTP, leftover answer files, Defender posture, PowerShell logging, SMBv1, WinRM, and the print spooler. Run `vesper.exe --list` for the full set.

## Output formats

Console, JSON, SARIF 2.1.0 (for VS Code and GitHub code scanning), Markdown, HTML, and CSV.

## License

Free to use. See the release notes for each version's details.
