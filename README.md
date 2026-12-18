# RILL · Release transparency

**Security review open for Windows 1.2.5.** Please hold off on running or sharing the application until the review is complete. Keep antivirus protections enabled. An unverified 1.2.6 candidate is being tested locally.

This repository contains release records for the closed-source RILL desktop companion. It does not distribute software, license keys or source code.

- [Security investigation and test results](SECURITY.md)
- [Release history](CHANGELOG.md)
- [SHA-256 of the public executable](SHA256SUMS.txt)

To identify a copy without opening RILL, open PowerShell in the extracted folder and run:

    Get-FileHash -Algorithm SHA256 -LiteralPath .\RILL.exe

Compare the full hash against the listed version. A match confirms file identity only. If a file differs, do not run it. Report the version, hash, detection name and timestamp privately to the server owner. Never post license keys, personal information or credentials.
