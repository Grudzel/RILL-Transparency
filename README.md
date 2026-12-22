# RILL · Release transparency

**Windows 1.2.9 is available as an optional update.** The 1.2.5 security review remains open. Avoid running 1.2.5. Keep antivirus protections enabled. If Windows blocks a file, leave it blocked and report the version and hash.

This repository contains release records for the closed-source RILL desktop companion. It does not distribute software, license keys or source code.

- [Security investigation and test results](SECURITY.md)
- [Release history](CHANGELOG.md)
- [SHA-256 of the public 1.2.9 executable](SHA256SUMS.txt)

To identify a copy without opening RILL, open PowerShell in the extracted folder and run:

    Get-FileHash -Algorithm SHA256 -LiteralPath .\RILL.exe

Compare the full hash against the listed version. A match confirms file identity only. If a file differs, do not run it. Report the version, hash, detection name and timestamp privately to the server owner. Never post license keys, personal information or credentials.
