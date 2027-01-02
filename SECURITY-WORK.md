# Security work

[Back to profile](https://github.com/GPLaider) · [Release verification](#verify-a-github-apk) · [Private reporting](#private-reporting)

## Published GitHub Security Advisories

Fifteen projects credit me as a reporter or finder on twenty-three published advisories. Their maintainers rated thirteen High and ten Medium.

### [MONAI Label](https://github.com/Project-MONAI/MONAILabel)

**3 High** · Fixed in [0.8.9](https://github.com/Project-MONAI/MONAILabel/releases/tag/0.8.9)

- [GHSA-7hvm-m6gm-295m](https://github.com/Project-MONAI/MONAILabel/security/advisories/GHSA-7hvm-m6gm-295m) — file access beyond configured Digital Slide Archive folders
- [GHSA-cx6w-x44r-6qhr](https://github.com/Project-MONAI/MONAILabel/security/advisories/GHSA-cx6w-x44r-6qhr) — label uploads outside approved XNAT projects
- [GHSA-xrxr-fjxj-fjmc](https://github.com/Project-MONAI/MONAILabel/security/advisories/GHSA-xrxr-fjxj-fjmc) — clients skipping HTTPS server certificate checks

### [Horilla HR](https://github.com/horilla/horilla-hr)

**2 High** · Fixed in [2.6.0](https://github.com/horilla/horilla-hr/releases/tag/2.6.0)

- [GHSA-323f-cwg4-cq64](https://github.com/horilla/horilla-hr/security/advisories/GHSA-323f-cwg4-cq64) — unauthorized helpdesk ticket claims and attachment listings
- [GHSA-9v3c-cfj2-pwr7](https://github.com/horilla/horilla-hr/security/advisories/GHSA-9v3c-cfj2-pwr7) — unauthorized changes to loans, fines and payslip statuses

### [OpenDJ](https://github.com/OpenIdentityPlatform/OpenDJ)

**2 High** · Fixed in [5.2.2](https://github.com/OpenIdentityPlatform/OpenDJ/releases/tag/5.2.2)

- [GHSA-754v-mfj2-mc7j](https://github.com/OpenIdentityPlatform/OpenDJ/security/advisories/GHSA-754v-mfj2-mc7j) — delegated users scheduling recurring tasks without required task privileges (shared credit)
- [GHSA-rvfv-gp54-pv4m](https://github.com/OpenIdentityPlatform/OpenDJ/security/advisories/GHSA-rvfv-gp54-pv4m) — unauthenticated LDAP ModifyDN `newRDN` memory exhaustion before DN length checks

### [Taskosaur](https://github.com/Taskosaur/Taskosaur)

**2 High** · Fixed in [0.1.5](https://github.com/Taskosaur/Taskosaur/releases/tag/v0.1.5)

- [GHSA-rgr6-4mr4-8pq8](https://github.com/Taskosaur/Taskosaur/security/advisories/GHSA-rgr6-4mr4-8pq8) — creating public share links for private-project tasks using workspace membership instead of project visibility
- [GHSA-wrpr-343p-f88j](https://github.com/Taskosaur/Taskosaur/security/advisories/GHSA-wrpr-343p-f88j) — reading and posting comments on private-project tasks without project membership

### [Rustguac](https://github.com/sol1/rustguac)

**1 High** · Fixed in [1.16.2](https://github.com/sol1/rustguac/releases/tag/v1.16.2)

- [GHSA-j7p8-7357-m73h](https://github.com/sol1/rustguac/security/advisories/GHSA-j7p8-7357-m73h) — admin-minted user tokens inheriting future elevated permissions after role promotion or OIDC login

### [mcp-ssh-manager](https://github.com/bvisible/mcp-ssh-manager)

**1 High** · Fixed in [4.6.3](https://github.com/bvisible/mcp-ssh-manager/releases/tag/v4.6.3)

- [GHSA-x8qh-hwx9-qjfg](https://github.com/bvisible/mcp-ssh-manager/security/advisories/GHSA-x8qh-hwx9-qjfg) — Windows restricted-mode command splitting mismatch allowing an unapproved PowerShell command

### [goxmldsig](https://github.com/russellhaering/goxmldsig)

**1 High** · Fixed in [1.6.2](https://github.com/russellhaering/goxmldsig/releases/tag/v1.6.2)

- [GHSA-88g8-7jmx-2v98](https://github.com/russellhaering/goxmldsig/security/advisories/GHSA-88g8-7jmx-2v98) — quadratic CPU use sorting namespace-prefixed attributes during XML canonicalization (shared credit, reported via `gosaml2`)

### [rConfig](https://github.com/rconfig/rconfig)

**1 High** · Fixed in [8.3.11](https://github.com/rconfig/rconfig/releases/tag/core-8.3.11)

- [GHSA-fcx5-chh3-6vmh](https://github.com/rconfig/rconfig/security/advisories/GHSA-fcx5-chh3-6vmh) — `update.sh` executing web-user-writable artisan and setup scripts as root

### [TastyIgniter](https://github.com/tastyigniter/TastyIgniter)

**3 Medium** · Fixed in [4.6.6](https://github.com/tastyigniter/TastyIgniter/releases/tag/v4.6.6) / [ti-theme-orange 4.6.3](https://github.com/tastyigniter/ti-theme-orange/releases/tag/v4.6.3) / [ti-ext-pages 4.1.4](https://github.com/tastyigniter/ti-ext-pages/releases/tag/v4.1.4)

- [GHSA-4499-mjg5-mmw6](https://github.com/tastyigniter/TastyIgniter/security/advisories/GHSA-4499-mjg5-mmw6) — unescaped `menu_description` rendered on the storefront and cart modal (shared credit)
- [GHSA-9ggx-j976-6rph](https://github.com/tastyigniter/TastyIgniter/security/advisories/GHSA-9ggx-j976-6rph) — unescaped `@lang()` output in checkbox and radio option descriptions on admin checkout settings
- [GHSA-x5fc-pvm6-5mhv](https://github.com/tastyigniter/TastyIgniter/security/advisories/GHSA-x5fc-pvm6-5mhv) — unescaped `@lang()` output on menu item titles in storefront navigation and admin summaries

### [Teable](https://github.com/teableio/teable)

**2 Medium** · Fixed in the [December 19, 2026 build](https://github.com/teableio/teable/releases/tag/release.2026-12-19T05-53-52Z.4424)

- [GHSA-x74h-ff2v-p399](https://github.com/teableio/teable/security/advisories/GHSA-x74h-ff2v-p399) — reading tables outside a share's scope
- [GHSA-47jf-x93v-fvp4](https://github.com/teableio/teable/security/advisories/GHSA-47jf-x93v-fvp4) — creating public view links without sharing permission

### [Typebot](https://github.com/baptisteArno/typebot.io)

**1 Medium** · Fixed in [3.21.0](https://github.com/baptisteArno/typebot.io/releases/tag/v3.21.0)

- [GHSA-cg6x-489q-462p](https://github.com/baptisteArno/typebot.io/security/advisories/GHSA-cg6x-489q-462p) — SMTP connections to private network addresses

### [Modoboa](https://github.com/modoboa/modoboa)

**1 Medium** · Fixed in [2.14.1](https://github.com/modoboa/modoboa/releases/tag/2.14.1)

- [GHSA-9jg4-6gh3-f9xr](https://github.com/modoboa/modoboa/security/advisories/GHSA-9jg4-6gh3-f9xr) — resellers bypassing resource limits through the v2 account update API (finder credit)

### [ProcessWire](https://github.com/processwire/processwire)

**1 Medium** · Fixed in [3.0.262](https://github.com/processwire/processwire/tree/3.0.262)

- [GHSA-g532-2w3c-p326](https://github.com/processwire/processwire/security/advisories/GHSA-g532-2w3c-p326) — unescaped parent page titles in the Recent Pages admin menu

### [AzuraCast](https://github.com/AzuraCast/AzuraCast)

**1 Medium** · Fixed in 0.24.4

- [GHSA-rf68-rpj6-qxwx](https://github.com/AzuraCast/AzuraCast/security/advisories/GHSA-rf68-rpj6-qxwx) — audit log storing plaintext credentials and exposing them to log-viewer roles

### [Thelia](https://github.com/thelia/thelia)

**1 Medium** · Fixed in `backoffice-default-twig-template` 1.3.7 / 1.4.4

- [GHSA-pvhf-cvc6-jg5w](https://github.com/thelia/thelia/security/advisories/GHSA-pvhf-cvc6-jg5w) — stored XSS in the back office through module descriptions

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
