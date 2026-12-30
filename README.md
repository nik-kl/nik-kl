## 🛡️ Coordinated vulnerability disclosure

I read the source code of open-source projects, look for security bugs, report them privately, and help maintainers fix them.

<!-- DISCLOSURES:START -->
![Public advisories](https://img.shields.io/badge/public_advisories-21-brightgreen?style=flat-square)
![CVEs](https://img.shields.io/badge/CVEs-6-blueviolet?style=flat-square)
![Focus](https://img.shields.io/badge/focus-self--hosted_web_apps-informational?style=flat-square)

| Project | Vulnerability | Severity | Status | Reference |
| :-- | :-- | :-: | :-: | :-- |
| [little-backup-box](https://github.com/outdoorbits/little-backup-box) | Unauthenticated OS command injection <sub>CWE-78/306</sub> | ![Critical 9.8](https://img.shields.io/badge/Critical_9.8-red?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/outdoorbits/little-backup-box/security/advisories/GHSA-gfmm-f56r-hjw7) |
| [VoiceHub](https://github.com/laoshuikaixue/VoiceHub) | Percent-encoded letter in the path skips the sign-in check <sub>CWE-288</sub> | ![Critical 9.8](https://img.shields.io/badge/Critical_9.8-red?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/laoshuikaixue/VoiceHub/security/advisories/GHSA-2579-c5vf-39ff) |
| [Volumio](https://github.com/volumio/volumio3-backend) | Unauthenticated OS command injection via Socket.IO callMethod <sub>CWE-78</sub> | ![Critical 9.8](https://img.shields.io/badge/Critical_9.8-red?style=flat-square) | ![fixed](https://img.shields.io/badge/fixed_%C2%B7_CVE--2026--160415-brightgreen?style=flat-square) | [CVE ↗](https://www.vulncheck.com/advisories/volumio-before-4.264-unauthenticated-os-command-injection-via-socket-io-callmethod) |
| [Kan](https://github.com/kanbn/kan) | Workspace admin takeover via memberPublicId in the invite callbackURL <sub>CWE-639</sub> | ![High 8.3](https://img.shields.io/badge/High_8.3-orange?style=flat-square) | ![fixed](https://img.shields.io/badge/fixed_%C2%B7_CVE--2026--160412-brightgreen?style=flat-square) | [CVE ↗](https://www.vulncheck.com/advisories/kan-before-0.9.0-workspace-admin-takeover-via-memberpublicid-in-invite-callbackurl) |
| [kener](https://github.com/rajnandan1/kener) | Subscriber token accepted as admin session <sub>CWE-287/863</sub> | ![High 8.1](https://img.shields.io/badge/High_8.1-orange?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/rajnandan1/kener/security/advisories/GHSA-84qw-6872-5648) |
| [AiDex](https://github.com/CSCSoftware/AiDex) | OS command injection <sub>CWE-78</sub> | ![High 7.8](https://img.shields.io/badge/High_7.8-orange?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/CSCSoftware/AiDex/security/advisories/GHSA-xwqr-wrm9-h3jx) |
| [McRogueFace](https://github.com/jmccardle/McRogueFace) | LDtk auto-rule larger than its pattern causes a heap buffer overflow write <sub>CWE-787</sub> | ![High 7.8](https://img.shields.io/badge/High_7.8-orange?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/jmccardle/McRogueFace/security/advisories/GHSA-mwr3-cvg7-pgcm) |
| [Glowroot](https://github.com/glowroot/glowroot) | LDAP login accepts an empty password <sub>CWE-287</sub> | ![High 7.4](https://img.shields.io/badge/High_7.4-orange?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/glowroot/glowroot/security/advisories/GHSA-wqqx-4vgc-85hm) |
| [Databasus](https://github.com/databasus/databasus) | MySQL/MariaDB restore runs client commands from the stored backup <sub>CWE-78/345</sub> | ![High 7.2](https://img.shields.io/badge/High_7.2-orange?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/databasus/databasus/security/advisories/GHSA-97fw-79v7-567r) |
| [Posta](https://github.com/goposta/posta) | Demoted or deleted admin keeps the admin API for up to 24 hours <sub>CWE-613/863</sub> | ![High 7.2](https://img.shields.io/badge/High_7.2-orange?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/goposta/posta/security/advisories/GHSA-3mmm-vg9c-9v84) |
| [filex](https://github.com/BRF-Tech/filex) | User becomes admin by entering an SSO admin's email address in the own profile <sub>CWE-287/269</sub> | ![High 7.1](https://img.shields.io/badge/High_7.1-orange?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/BRF-Tech/filex/security/advisories/GHSA-qc5c-w2ff-j88w) |
| [MailFlow](https://github.com/maathimself/mailflow) | Invited user becomes admin by registering with an SSO admin's address <sub>CWE-269/287</sub> | ![High 7.1](https://img.shields.io/badge/High_7.1-orange?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE--2026--161882-blue?style=flat-square) | [CVE ↗](https://www.vulncheck.com/advisories/mailflow-before-4.8.1-privilege-escalation-via-sso-first-sign-in-account-linking) |
| [zip-lib](https://github.com/fpsqdb/zip-lib) | Path traversal in extract() via symlink chain <sub>CWE-22/59</sub> | ![Medium 6.5](https://img.shields.io/badge/Medium_6.5-yellow?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/fpsqdb/zip-lib/security/advisories/GHSA-qmrc-492f-w892) |
| [FS PBX](https://github.com/nemerald-voip/fspbx) | Unauthenticated file write (Polycom log upload) <sub>CWE-306</sub> | ![Medium 6.5](https://img.shields.io/badge/Medium_6.5-yellow?style=flat-square) | ![fixed](https://img.shields.io/badge/fixed_%C2%B7_CVE--2026--149678-brightgreen?style=flat-square) | [CVE ↗](https://www.cve.org/CVERecord?id=CVE-2026-149678) |
| [kener](https://github.com/rajnandan1/kener) | OTP verification bypass via null comparison <sub>CWE-287</sub> | ![Medium 6.5](https://img.shields.io/badge/Medium_6.5-yellow?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/rajnandan1/kener/security/advisories/GHSA-w3gv-45f5-h536) |
| [McRogueFace](https://github.com/jmccardle/McRogueFace) | VoxelGrid size wraps around, later reads and writes go outside the voxel buffer <sub>CWE-190</sub> | ![Medium 5.5](https://img.shields.io/badge/Medium_5.5-yellow?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/jmccardle/McRogueFace/security/advisories/GHSA-jxv4-qwrp-8hq6) |
| [antipode](https://github.com/eliorpom-cmd/antipode) | Symlinked .claude folder gets past the agent config checks <sub>CWE-184</sub> | ![Medium 4.6](https://img.shields.io/badge/Medium_4.6-yellow?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/eliorpom-cmd/antipode/security/advisories/GHSA-f8wv-jgjq-7p33) |
| [antipode](https://github.com/eliorpom-cmd/antipode) | Preflight misses agent config on the fork's default branch <sub>CWE-1023</sub> | ![Medium 4.6](https://img.shields.io/badge/Medium_4.6-yellow?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/eliorpom-cmd/antipode/security/advisories/GHSA-4vq4-vmqp-75qj) |
| [McRogueFace](https://github.com/jmccardle/McRogueFace) | Tiled map with fewer tiles than width\*height causes a heap read past the tile buffer <sub>CWE-125</sub> | ![Medium 4.4](https://img.shields.io/badge/Medium_4.4-yellow?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/jmccardle/McRogueFace/security/advisories/GHSA-cm8r-gfpv-mgfp) |
| [antipode](https://github.com/eliorpom-cmd/antipode) | Unknown slash commands block later bot commands <sub>CWE-410</sub> | ![Medium 4.3](https://img.shields.io/badge/Medium_4.3-yellow?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/eliorpom-cmd/antipode/security/advisories/GHSA-4c2q-9985-9rhg) |
| [McRogueFace](https://github.com/jmccardle/McRogueFace) | Game API server answers any web origin, so another site can read and drive a running game <sub>CWE-942</sub> | ![Medium 4.2](https://img.shields.io/badge/Medium_4.2-yellow?style=flat-square) | ![published](https://img.shields.io/badge/published_%C2%B7_CVE_pending-blue?style=flat-square) | [Advisory ↗](https://github.com/jmccardle/McRogueFace/security/advisories/GHSA-3pp4-r3c8-pjvc) |

<sub>More reports are in coordinated disclosure right now. They show up here once a fix is out. Thanks to every maintainer who took the time to look into a report and ship a fix. 💚</sub>

🏡 More on how I work and what I hold to: **[0w30.uk ↗](https://0w30.uk)**
<!-- DISCLOSURES:END -->

<details>
<summary><b>How I report</b></summary>
<br>

- I report privately: through GitHub's private vulnerability reporting where it's enabled, otherwise by e-mail to the maintainers.
- I only test on my own local setups, never on other people's live systems.
- Every report comes with steps you can reproduce in a few minutes, and I offer a fix or test your patch if you like.
- I use AI tools to help me read code, test and write. Every finding is reproduced in a local lab before I report it.
- Maintainers hear from me first. If I get no answer, I ask a CVE authority such as VulnCheck to coordinate, and they decide when a record goes public.

</details>

### 🤝 Maintainers

Found your project in the table, or want a second pair of eyes on your auth code? Open an issue on one of my repos or mail me at git@0w30.uk. I'm happy to help with fixes and test patches.

💡 **Tip:** turn on [private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/configuring-private-vulnerability-reporting-for-a-repository) for your repo (Settings → Security). It gives researchers a private channel to reach you, and it only takes a minute.
