# Security work

[Back to profile](https://github.com/GPLaider) · [Release verification](#verify-a-github-apk) · [Private reporting](#private-reporting)

## Published GitHub Security Advisories

Four projects credit me as a reporter on eight published advisories. Their maintainers rated five High and three Medium.

### [MONAI Label](https://github.com/Project-MONAI/MONAILabel)

**3 High** · Fixed in [0.8.9](https://github.com/Project-MONAI/MONAILabel/releases/tag/0.8.9)

- [GHSA-7hvm-m6gm-295m](https://github.com/Project-MONAI/MONAILabel/security/advisories/GHSA-7hvm-m6gm-295m) — file access beyond configured Digital Slide Archive folders
- [GHSA-cx6w-x44r-6qhr](https://github.com/Project-MONAI/MONAILabel/security/advisories/GHSA-cx6w-x44r-6qhr) — label uploads outside approved XNAT projects
- [GHSA-xrxr-fjxj-fjmc](https://github.com/Project-MONAI/MONAILabel/security/advisories/GHSA-xrxr-fjxj-fjmc) — clients skipping HTTPS server certificate checks

### [Horilla HR](https://github.com/horilla/horilla-hr)

**2 High** · Fixed in [2.6.0](https://github.com/horilla/horilla-hr/releases/tag/2.6.0)

- [GHSA-323f-cwg4-cq64](https://github.com/horilla/horilla-hr/security/advisories/GHSA-323f-cwg4-cq64) — unauthorized helpdesk ticket claims and attachment listings
- [GHSA-9v3c-cfj2-pwr7](https://github.com/horilla/horilla-hr/security/advisories/GHSA-9v3c-cfj2-pwr7) — unauthorized changes to loans, fines and payslip statuses

### [Teable](https://github.com/teableio/teable)

**2 Medium** · Fixed in the [December 19, 2026 build](https://github.com/teableio/teable/releases/tag/release.2026-12-19T05-53-52Z.4424)

- [GHSA-x74h-ff2v-p399](https://github.com/teableio/teable/security/advisories/GHSA-x74h-ff2v-p399) — reading tables outside a share's scope
- [GHSA-47jf-x93v-fvp4](https://github.com/teableio/teable/security/advisories/GHSA-47jf-x93v-fvp4) — creating public view links without sharing permission

### [Typebot](https://github.com/baptisteArno/typebot.io)

**1 Medium** · Fixed in [3.21.0](https://github.com/baptisteArno/typebot.io/releases/tag/v3.21.0)

- [GHSA-cg6x-489q-462p](https://github.com/baptisteArno/typebot.io/security/advisories/GHSA-cg6x-489q-462p) — SMTP connections to private network addresses

## Apache Pinot CVEs

Apache credits me as the finder of two authorization flaws fixed in Pinot 1.6.1.

- [CVE-2026-140135 finder credit](https://github.com/CVEProject/cvelistV5/blob/2184ef5386e2aaecc3dc21f3c3f5624afc12267b/cves/2026/140xxx/CVE-2026-140135.json#L96-L100) and [GHSA-3p6f-qrhw-j5xv](https://github.com/advisories/GHSA-3p6f-qrhw-j5xv) — reading underlying tables without permission
- [CVE-2026-140181 finder credit](https://github.com/CVEProject/cvelistV5/blob/8f4994783e16159acd6b0e6ff91932073a7a46ca/cves/2026/140xxx/CVE-2026-140181.json#L96-L100) and [GHSA-wx33-3p8w-5v26](https://github.com/advisories/GHSA-wx33-3p8w-5v26) — changing logical table mappings without permission

## Release acknowledgments

- [Navidrome v0.66.0](https://github.com/navidrome/navidrome/releases/tag/v0.66.0) — lyrics file access outside the library
- [Grav 2.2.46](https://github.com/getgrav/grav/releases/tag/2.2.46) — access to unpublished or restricted pages, shared credit
- [Snipe-IT v8.8.7](https://github.com/grokability/snipe-it/releases/tag/v8.8.7) — [security contributor credit](https://github.com/grokability/snipe-it/blob/03d654c5291ac5bcc698c03b01b0c517ca540bfb/.all-contributorsrc#L6304-L6310)

## Security decisions in my projects

- My [Ventoid](https://github.com/GPLaider/Ventoid) app shows the target model and capacity and asks before erasing the drive, as documented in its [threat model](https://github.com/GPLaider/Ventoid/blob/master/docs/THREAT_MODEL.md).
- Release attestations for [Ventoid 1.0.1](https://github.com/GPLaider/Ventoid/attestations/86941986) and [Rufid 1.0.0](https://github.com/GPLaider/rufid/attestations/86498967) tie the published APKs to their build workflows.
- [F-Droid](https://verification.f-droid.org/packages/io.github.gplaider.keliboard/) independently rebuilt [KeliBoard](https://github.com/GPLaider/KeliBoard) 4.0.6 from source and confirmed that it matched the published APK.
- My [dnfast pull request #5](https://github.com/GPLaider/dnfast/pull/5) adds local rollback checks for older metadata against cached state, documented in the [safety notes](https://github.com/GPLaider/dnfast/blob/main/docs/safety.md#metadata-and-cache-integrity). These checks do not detect a mirror that withholds newer updates indefinitely.

### Verify a GitHub APK

Download `Ventoid_1.0.1.apk` from the [Ventoid v1.0.1 release](https://github.com/GPLaider/Ventoid/releases/tag/v1.0.1), then run this command. The GitHub CLI verifies the repository, workflow and release tag for the downloaded file.

```sh
gh attestation verify Ventoid_1.0.1.apk \
  --repo GPLaider/Ventoid \
  --signer-workflow GPLaider/Ventoid/.github/workflows/github-release.yml \
  --source-ref refs/tags/v1.0.1
```

## Private reporting

Report vulnerabilities in my projects privately through GitHub.

[Ventoid](https://github.com/GPLaider/Ventoid/security/advisories/new) · [Rufid](https://github.com/GPLaider/rufid/security/advisories/new) · [KeliBoard](https://github.com/GPLaider/KeliBoard/security/advisories/new) · [dnfast](https://github.com/GPLaider/dnfast/security/advisories/new) · [zipzip](https://github.com/GPLaider/zipzip/security/advisories/new)

Include the affected version and the impact. Keep details out of public issues and omit secrets and personal data.
