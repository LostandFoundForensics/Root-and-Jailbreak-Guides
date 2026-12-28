# Root and Jailbreak Guides — 2026

Two companion field references for examiners, students, tool builders, and enthusiasts, written and published by **Lost and Found Forensics**.

| Volume | Pages | Overview |
| --- | --- | --- |
| [**ROOTED** — Android Access, Rooting, and Forensic Acquisition in the Age of Verified Boot](ROOTED_Android_2026.pdf) | 63 | A 2026 reference on Android security, rooting, logical forensic acquisition, and preserving evidence. |
| [**ENCLAVE** — iOS Access, Jailbreaking, and Forensic Acquisition in the Age of the Secure Enclave](ENCLAVE_iOS_2026.pdf) | 53 | A 2026 reference on iOS security and the Secure Enclave, jailbreaking, backups, logical forensic acquisition, and preserving evidence. |

## Verify your download

SHA-256 checksums are also listed in [SHA256SUMS.txt](SHA256SUMS.txt).

```text
f4ad5393e7903fcfc26988d4428e25c08202acba1c7b4f2f41f9a64d9b7394f9  ENCLAVE_iOS_2026.pdf
cb9d35aca577243279ab103a710270c76e1b052222582e6d978f4cf510eb295b  ROOTED_Android_2026.pdf
```

From the folder containing both PDFs and `SHA256SUMS.txt`:

- Linux: `sha256sum -c SHA256SUMS.txt`
- macOS: `shasum -a 256 -c SHA256SUMS.txt`
- Windows PowerShell: `Get-FileHash .\ROOTED_Android_2026.pdf, .\ENCLAVE_iOS_2026.pdf -Algorithm SHA256`, then compare the results with the values above.

## License

© 2026 Lost and Found Forensics. Both volumes are licensed under [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/). See [LICENSE](LICENSE). All commercial rights are reserved to Lost and Found Forensics. For commercial licensing, contact Lost and Found Forensics.

## Notices

**PUBLIC RELEASE — UNLIMITED DISTRIBUTION**

These are private publications. They are not produced, reviewed, endorsed, or cleared by the U.S. Department of Defense or any government agency.

**Not legal advice.** These works are for education and research. Laws vary by jurisdiction and change. Consult qualified counsel before any examination.

**Lawful use only.** Use these techniques only on devices and accounts you own or are legally authorized to examine (a warrant, written consent, or a lawful policy). Unauthorized access may violate the Computer Fraud and Abuse Act (CFAA, 18 U.S.C. § 1030), the Electronic Communications Privacy Act / Stored Communications Act (ECPA/SCA, 18 U.S.C. § 2701 et seq.), the Wiretap Act (18 U.S.C. § 2511), DMCA § 1201, and state laws. Lost and Found Forensics does not host, mirror, or distribute circumvention or exploit tools.

## From the Publisher: Lost and Found Forensics and LoKi

[Lost and Found Forensics](https://github.com/LostandFoundForensics) also develops **LoKi (Logical Knowledge Integrator)**, a tool for consent-based logical acquisition and cryptographic verification of mobile evidence. LoKi performs logical, read-only acquisition, does not bundle pymobiledevice3, libimobiledevice, or other third-party tools named in these guides, and contains no exploits. These guides are separate publications and do not require LoKi.
