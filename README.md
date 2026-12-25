## Hexward Labs | Cybersecurity Tools + AI

Nizar Tuanku builds **Hexward Labs**: self-hosted Cybersecurity tools for MSPs and network engineers. Single Go binary, SQLite, offline licence check, no telemetry, no phone-home. Every repository below is the free edition — the same engine as the paid tiers, Apache-2.0.

**New: AI Assist in every tool.** An optional ✨ Explain button turns a finding into plain language and a short list of what to check, using a small language model on your own hardware ([hexward-ai](https://github.com/nizartuanku/hexward-ai)). Off by default; the engine still decides every finding and severity.

### Start here

| If you want to… | Open this | See it before you run it |
|---|---|---|
| Migrate a firewall between vendors (ASA / FTD / PAN-OS / FortiGate / Check Point) with every unconverted item listed | [**RuleForge**](https://github.com/nizartuanku/ruleforge) | [Sample conversion report](https://github.com/nizartuanku/ruleforge/blob/main/docs/samples/asa-to-panos-conversion-process-report.pdf) · [final migration report](https://github.com/nizartuanku/ruleforge/blob/main/docs/samples/asa-to-panos-final-migration-report.pdf) |
| Find the shadowed, permissive and drifted rules in a config you already have | [**RuleHawk**](https://github.com/nizartuanku/rulehawk) | [Six sample configs](https://github.com/nizartuanku/rulehawk/tree/main/docs/samples) — the ASA one yields 10 findings, 2 high |
| Stop a certificate from taking production down | [**CertLight**](https://github.com/nizartuanku/certlight) | Run it, add a host, results in seconds |
| Read the cross-vendor gotchas without installing anything | [**Firewall migration notes**](https://github.com/nizartuanku/firewall-migration-notes) | [FortiGate central NAT](https://github.com/nizartuanku/firewall-migration-notes/blob/main/fortigate-central-nat.md) |

If one of these saves you an hour, a ⭐ on the repo is how the next engineer finds it.

**Multi-vendor by design.** Cisco, Palo Alto, Check Point and Fortinet are the base for every Hexward tool that reads firewall data. RuleForge covers all four today. RuleHawk audits Cisco ASA, Palo Alto, Check Point and FortiGate today (since v0.2.0), with Cisco FTD next.

### The whole line

| Tool | The question it answers | Port |
|---|---|---|
| [CertLight](https://github.com/nizartuanku/certlight) | Is our TLS about to expire — or badly configured? | `:8422` |
| [Attack Surface Monitor](https://github.com/nizartuanku/attack-surface-monitor) | What do we actually expose to the internet? | `:8423` |
| [Decoy](https://github.com/nizartuanku/decoy) | Is someone already inside? | `:8424` |
| [Patchlight](https://github.com/nizartuanku/patchlight) | Which CVEs are actually exploited — and affect us? | `:8425` |
| [RuleHawk](https://github.com/nizartuanku/rulehawk) | Does our firewall still mean what we think it means? | `:8426` |
| [Loglight](https://github.com/nizartuanku/loglight) | If something were attacking us right now, would we know? | `:8427` |
| [RuleForge](https://github.com/nizartuanku/ruleforge) | Can we move this firewall to another vendor without losing a rule? | `:8428` |
| [DmarcWatch](https://github.com/nizartuanku/dmarcwatch) | Who is sending mail as our domain? | `:8429` |
| [TenantWatch](https://github.com/nizartuanku/tenantwatch) | Is our Microsoft 365 / Google Workspace tenant configured the way we think? | `:8430` |
| [Posture Report](https://github.com/nizartuanku/posture-report) | One score across the whole stack — what is it this week? | `:8432` |
| [TopoLight](https://github.com/nizartuanku/topolight) | What does the physical network look like right now, and what is the root cause? | `:8433` |
| [AuditLight](https://github.com/nizartuanku/auditlight) | What would an assessor find — before the assessor does? | `:8431` |
| [hexward-ai](https://github.com/nizartuanku/hexward-ai) | What does this finding mean, in plain words — without leaving my network? | `:8435` |

They work as a system: every tool can emit findings as syslog, and **Loglight** folds them into kill-chain incidents. Pro and Team tiers (higher limits, more alert channels, team features) are on Whop — **[all products](https://whop.com/nizar-tuanku?utm_source=github&utm_medium=profile)**, 14-day trial on the monitoring and audit tools (RuleForge is sold per project or monthly, with the free edition as its trial), key delivered by DM right after checkout. Running Cisco Secure Firewall? [Firewall Operations Platform](https://whop.com/nizar-tuanku/firewall-ops-platform?utm_source=github&utm_medium=profile) covers FMC/FTD operations.

### Learn Cisco Secure Firewall, Cisco ISE and more

Study Packs are the written companion to the YouTube lessons: notes, a lab, a checklist and practice questions, with a certificate at the end. Independent training; not affiliated with Cisco. Each Study Pack includes a 110-question mock exam with every option explained. Status on 25 December 2026:

- [**FMC & FTD Study Pack**](https://whop.com/nizar-tuanku/fmc-ftd-study-pack/?utm_source=github&utm_medium=profile&utm_campaign=studypack) — Cisco Secure Firewall for 300-710 SNCF. All 136 lessons in 16 modules are live, including an Exam Gap module. Free labs: [fmc-ftd-labs](https://github.com/nizartuanku/fmc-ftd-labs)
- [**Cisco ISE Study Pack**](https://whop.com/nizar-tuanku/cisco-ise-study-pack/?utm_source=github&utm_medium=profile&utm_campaign=studypack_ise) — Cisco ISE for 300-715 SISE. 60 of 62 use cases are live, from 802.1X to TrustSec and ZTNA. Free labs: [ise-labs](https://github.com/nizartuanku/ise-labs)
- [**Cisco SDSI Design Study Pack**](https://whop.com/nizar-tuanku/cisco-sdsi-study-pack/?utm_source=github&utm_medium=profile&utm_campaign=studypack_sdsi) — security design for 300-745 SDSI. All 18 lessons are live, one per exam objective, each with a design walkthrough. The videos start on YouTube on 5 January 2027. Free labs: [sdsi-labs](https://github.com/nizartuanku/sdsi-labs)
- In production: SSCA 300-740 and SCOR 350-701
- Need a second pair of eyes? [FMC/FTD Health Check](https://whop.com/nizar-tuanku/fmc-ftd-health-check/?utm_source=github&utm_medium=profile) · [Firewall Migration Config Review](https://whop.com/nizar-tuanku/firewall-migration-review/?utm_source=github&utm_medium=profile) — fixed price, async, no access to your systems

### Writing and video

Real migrations, real attacks, practical fixes — one mistake per post: [Hexward Labs on LinkedIn](https://www.linkedin.com/company/143576107/) · [YouTube](https://www.youtube.com/@nizartuanku) · [Documentation hub](https://nizartuanku.github.io)
