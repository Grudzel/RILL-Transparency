# Security review · open

This is a developer self-review. No independent security certification or vendor clearance has been received.

## Public 1.2.5

A submitted screenshot showed 5 of 68 detections on VirusTotal, from Arctic Wolf, Kaspersky, McAfee Scanner, SecureAge and Trapmine. This is the reported result at submission time. The detection count alone cannot determine whether the executable is malicious.

The screenshot hash matched the local protected build, the executable inside the public ZIP and the decoded updater payload at review time. The update signature verified with the local release public key. The executable lacked Windows Authenticode signing. Separate rebuilds of both variants matched after normalizing the compiler timestamp and module identifiers. The Obfuscar 2.2.50 archive matched NuGet and the 145 nonempty tool entries checked matched. No paired vendor results establish whether obfuscation affected detections.

The public release included an optional auto clicker, even though the separate Automations page had been removed. The clicker could send mouse input and register a global hotkey. The passive input overlay observes mouse button events. The app checks the foreground process. Calibration checks screen corners and OCR reads a chosen area. Recognized names and history can be saved locally. The reviewed client code did not show screenshot uploads, unrelated credential access, startup persistence or keyboard recording.

Two application HTTPS hosts were identified in both variants. The licensing service at rill-api.ill-ev10.workers.dev receives the license key, installation public key, signed proof, timestamp, nonce and version. The updater at rill-admin.ill-ev10.workers.dev supplies release information and signed updates. Runtime traffic has not been independently captured.

No direct WMI query, network adapter enumeration or debugger check was identified in the reviewed paths. Compiler debugging attributes do not establish debugger detection. The reported tags remain unexplained without process-level traces. Limited local logs did not resolve them.

## Local 1.2.6 candidate

Static checks of plain and protected executables confirmed removal of synthetic mouse input and global hotkey imports. Raw mouse input remains for passive display. No new application network host was identified. Build inputs now use an explicit client source list and check the Obfuscar archive and tool files. The updater rejects downgrades, including server-requested rollbacks.

Plain and protected test harnesses passed screenshot OCR at two crop widths, timer and alert logic, drag/position retention, click-through, passive button counting, navigation list checks, malformed key rejection, synthetic lease expiry and revocation checks, older and equal version rejection and an invalid update signature check. These were offline component tests, not end-to-end live license or installation tests.

## Still required

Obtain detailed behavior traces, compare both original builds with the same engines in isolation and request vendor analysis. The candidate has not undergone a comparable antivirus scan. No false-positive determination has been made. Complete runtime network and persistence checks and review update channel isolation before release.
