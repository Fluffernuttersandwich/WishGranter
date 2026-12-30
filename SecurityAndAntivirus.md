# Security, Malware & Antivirus False Positives

## Overview

The security of Wish Granter and its users is something
I take seriously. Occasionally, Windows Defender may
flag certain mods included in Wish Granter as potential
malware or Trojans.

These reports have primarily involved native ASI-based
mods. Investigations into previously reported files
have not identified clear evidence of malware or
malicious obfuscation.

However, no software distribution platform, antivirus
scanner, or static analysis can guarantee that a file
is completely safe.

## Why Are ASI Mods Flagged?

Unlike traditional PAK mods, ASI mods are native
Windows libraries that interact directly with the
game's executable and memory.

Depending on their functionality, these mods may use:

- Runtime function hooking and detouring.
- Process memory reading and modification.
- Dynamic machine code generation.
- Memory allocation and protection changes.
- Dynamic library loading.
- Game engine signature scanning.

These are legitimate programming techniques that allow
mod authors to introduce functionality that would
otherwise be difficult or impossible through
traditional modding.

Unfortunately, malware can also employ these techniques.

Antivirus software uses signatures, heuristics, machine
learning, and behavioral analysis to identify potential
threats. This can result in legitimate software being
incorrectly classified as malware.

This is known as a **false positive**.

## Nexus Mods Security

The majority of mods included in Wish Granter are
distributed directly through Nexus Mods.

Nexus Mods employs malware scanning as part of its
file distribution process, providing an additional
layer of security.

Several ASI mods reported by Wish Granter users have
remained publicly available on Nexus Mods without
reported malware detections from the platform.

While reassuring, this does not constitute an absolute
guarantee of safety.

## Wabbajack Distribution & File Integrity

Wish Granter is distributed through Wabbajack, which
provides additional safeguards against unauthorized
file modification, substitution, and corruption.

Rather than distributing an enormous prepackaged
collection of third-party mods, Wabbajack primarily
downloads the original archives from their respective
distribution sources.

When a release of Wish Granter is compiled, Wabbajack
records the required download sources, file versions,
hashes, and installation instructions.

### Distribution Safeguards

| Safeguard | Description |
| --- | --- |
| Source Traceability | Downloads are associated with known distribution sources. |
| Nexus Mods Integration | Nexus downloads reference specific game, mod, and file IDs. |
| File Integrity | Downloaded archives are checked against expected file hashes. |
| Version Control | Specific versions of mods are referenced by each modlist release. |
| Tampering Detection | Unexpected file modifications will ordinarily result in a hash mismatch. |
| External Sources | Wabbajack maintains an allowlist for external download sources. |
| Reproducibility | Installations are reconstructed using known archives, configurations, and intended patches. |

These safeguards reduce the risk of unauthorized
file substitution and accidental corruption during
distribution.

It is important to understand that file integrity
verification is not the same as malware detection.

Wabbajack verifies that downloaded files match the
expected files used to compile the modlist. It does
not independently certify that the original files
are free of malware.

Wabbajack's hashing mechanism is also not a
cryptographic code-signing system.

### Wabbajack Documentation

- [Wabbajack GitHub](https://github.com/wabbajack-tools/wabbajack)
- [Wabbajack Documentation](https://wiki.wabbajack.org/)
- [Hashing Overview](https://wiki.wabbajack.org/technical_talk/Hashing%20Overview.html)

## Additional Security Investigations

When users report antivirus detections, I have
conducted additional AI-assisted static analysis of
the affected mod archives and native binaries.

Depending on the file, these investigations may
include examination of:

- Executable structure and PE headers.
- Imported Windows APIs.
- Embedded strings and library identifiers.
- Executable section entropy.
- Potential executable packing.
- Potential malicious obfuscation.
- Suspicious network-related functionality.
- Indicators of credential theft.
- Indicators of malicious persistence.
- Indicators of ransomware or cryptocurrency mining.
- Indicators of antivirus tampering.
- Consistency with the mod's advertised functionality.

These investigations provide an additional layer of
scrutiny beyond the original distribution platform.

Static analysis is not a substitute for comprehensive
reverse engineering, dynamic sandbox testing, or
professional malware analysis.

## Example: Strangers ASI v1.0.0

One example of a reported Windows Defender detection
involved `StrangersAsi.asi`, developed by Danyo123.

The reported file was examined through static binary
analysis.

### Identified Programming Libraries

| Library | Purpose |
| --- | --- |
| PolyHook 2 | Runtime function hooking and detouring. |
| AsmJit | Dynamic machine code generation. |
| Zydis | Machine instruction disassembly and analysis. |

These libraries are consistent with the requirements
of advanced native game modifications.

### Identified Windows APIs

The binary imports several Windows functions commonly
associated with runtime hooking and memory manipulation:

- `VirtualProtect`
- `VirtualAlloc`
- `ReadProcessMemory`
- `WriteProcessMemory`
- `CreateThread`
- `GetProcAddress`
- `LoadLibraryA`
- `IsDebuggerPresent`

These functions have legitimate applications in game
modding, but their presence may also contribute to
heuristic antivirus detections.

The binary also contains readable strings relating to
STALKER 2, NPC behavior, game engine hooks, UE4SS
compatibility, and compatibility with other mods.

### Analysis Results

| Assessment | Findings |
| --- | --- |
| Executable structure | Conventional Windows x64 binary. |
| Malicious obfuscation | No obvious indicators identified. |
| Executable packing | No obvious indicators identified. |
| Conventional networking imports | None identified. |
| Runtime memory manipulation | Present and consistent with native modding. |
| Game-specific functionality | Identifiable within the binary. |
| Dynamic sandbox testing | Not performed. |
| Overall assessment | Suspected antivirus false positive. |

### File Identification

- Mod: Strangers ASI
- Version: 1.0.0
- Nexus Mods ID: 3639
- Binary: `StrangersAsi.asi`
- File size: 1,375,744 bytes

SHA-256:

`20548054ebeeef74c9273bb047120ecadc9a10f971c7e646a9f52e1781da4987`

The findings provide a plausible explanation for the
Windows Defender detection and are consistent with
the advertised functionality of the mod.

This assessment applies to the specific binary
identified by the SHA-256 hash above, not necessarily
to future versions of the mod.

## How to Independently Verify a File

Users are encouraged to independently investigate
antivirus detections if they have concerns.

### VirusTotal

[VirusTotal](https://www.virustotal.com/) allows users
to check files against multiple antivirus engines.

You can search for a file's SHA-256 hash or upload
the affected file for analysis.

A small number of heuristic detections does not
automatically establish that a file is malicious.
Likewise, zero detections does not guarantee safety.

### Microsoft Security Intelligence

[Microsoft File Submission](https://www.microsoft.com/en-us/wdsi/filesubmission)

Microsoft provides a service for submitting files
that may have been incorrectly classified as malware
by Windows Defender.

Users and mod authors can submit affected files
directly to Microsoft for further investigation.

If Microsoft confirms a false positive, it may
correct the detection through a future security
intelligence update.

## Reporting a Potential Security Issue

If Windows Defender or another antivirus application
flags a file included in Wish Granter, please provide
the following information when reporting it:

- Your current Wish Granter revision.
- The affected mod name and version, if known.
- The name of the affected file.
- The full file path.
- The antivirus application used.
- The exact threat detection name.
- A screenshot of the antivirus detection.
- A VirusTotal report, if available.
- The file's SHA-256 hash, if available.

For Windows Defender, detection details can be found
under:

**Windows Security > Virus & threat protection >
Protection history**

Please do not assume that a detection is automatically
a false positive simply because the file is a mod.

Keep the affected file quarantined until the detection
has been adequately investigated.

## Defense in Depth

Wish Granter benefits from several complementary
layers of security and scrutiny:

1. Original mod distribution through known sources.
2. Nexus Mods malware screening.
3. Wabbajack source traceability.
4. Wabbajack file integrity verification.
5. Modlist curator oversight and testing.
6. Additional investigation of reported detections.
7. Community reporting and independent verification.

Each layer serves a different purpose, and none
provides an absolute guarantee on its own.

Together, they help reduce the risks associated with
installing and maintaining a large modlist.

## Final Remarks

Security concerns are always welcome and will be
taken seriously.

Based on investigations conducted to date, several
reported ASI malware detections appear consistent
with antivirus false positives caused by legitimate
runtime hooking and memory manipulation techniques.

However, every new detection should be evaluated
on its own merits.

I would much rather have a community member report
a potential security concern than ignore one.

Thank you to everyone who helps keep Wish Granter
safe, stable, and enjoyable for the community.

— FinFNS
