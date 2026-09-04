# ABC Enterprise — ISMS Scope Statement

| | |
|---|---|
| **Document ID** | ISMS-SCOPE-001 |
| **Version** | 1.0 |
| **Date** | 2026-09-04 |
| **Owner** | Ravi Puri, Information Security Program Owner |
| **Status** | Draft — Phase A, Mini ISMS |
| **Framework** | ISO/IEC 27001:2022, Clause 4.3 |

---

## 1. Purpose

This document defines the boundaries of the Information Security Management System (ISMS) for ABC Enterprise, in accordance with ISO/IEC 27001:2022 Clause 4.3. It establishes what is included within the ISMS and what is explicitly excluded, along with the reasoning behind those boundaries. This scope statement is the foundation for all subsequent ISMS artifacts, including the Information Security Policy, Risk Register, and Statement of Applicability.

## 2. Organizational Context (Clause 4.1)

ABC Enterprise is a fictional mid-sized professional and financial services organization headquartered in New York, NY. The organization is structured across six core business functions — Executive, Human Resources, Finance, Information Technology, Operations, and Sales — supported by a dedicated Cybersecurity function responsible for the design, implementation, and operation of the organization's security controls.

## 3. Note on Simulation Scope

This ISMS is developed and demonstrated within a self-hosted home lab environment (VMware Workstation Pro, Windows Server Active Directory, and a Wazuh SIEM deployment) that models a representative subset of ABC Enterprise's infrastructure rather than a full-scale production environment. Department populations, system counts, and network topology in the lab are illustrative, not literal headcount figures. Where the lab's technical build lags behind what a real organization of this description would operate (for example, cloud infrastructure or a second physical site), those areas are explicitly marked out of scope below rather than assumed or glossed over. This scope statement will be revised as the underlying lab infrastructure grows.

## 4. ISMS Scope Statement

> The ABC Enterprise Information Security Management System covers the people, processes, and technology involved in the administration, operation, and defense of the organization's internal corporate IT environment, as deployed at its New York headquarters. This includes identity and access management, endpoint and server infrastructure, network security controls, and continuous security monitoring for all in-scope systems and the personnel who administer or use them.

## 5. Scope Summary

| Category | In Scope | Out of Scope |
|---|---|---|
| Locations | New York, NY (headquarters) | London (planned, not yet operational) |
| Identity infrastructure | `abcenterprise.local` Active Directory domain | — |
| Endpoints | Domain-joined servers and workstations | Personally owned / BYOD devices |
| Cloud infrastructure | — | AWS environment (planned, not yet built) |
| Monitoring | Wazuh SIEM and its monitored agents | — |
| Business functions | Executive, HR, Finance, IT, Operations, Sales, Cybersecurity | Third-party vendor environments (see Phase B) |
| Data | Internal corporate/operational data | Real customer or client production data (none processed; see §8) |

## 6. In-Scope Business Functions

- Executive
- Human Resources
- Finance
- Information Technology
- Operations
- Sales
- Cybersecurity

All personnel in these functions, and the systems they use to perform their roles, fall within the ISMS boundary.

## 7. In-Scope Locations

The ISMS currently covers the organization's New York headquarters only. This is the sole operational site represented in the lab environment as of this document's version.

## 8. In-Scope Systems and Assets

- **Identity and Access Management:** the `abcenterprise.local` Active Directory domain, including domain controllers, organizational unit structure, security groups, and delegated administrative access.
- **Endpoints:** domain-joined Windows servers and workstations administered by IT and Cybersecurity.
- **Security Monitoring:** the Wazuh SIEM platform and all endpoints reporting to it, including configuration assessment, log collection, and alerting.
- **Network Security Controls:** host-based firewall policy enforced via Group Policy across in-scope endpoints.

## 9. Out of Scope

The following are explicitly excluded from the current ISMS boundary. Exclusions are stated here rather than left implicit, consistent with ISO 27001's requirement that scope boundaries be justified, not assumed:

- **Cloud infrastructure (AWS):** planned for future build-out under the organization's Cloud Security function; not yet implemented, and therefore not yet governed by this ISMS. Scope will be revised at that time.
- **London site:** planned future expansion; no infrastructure currently exists there.
- **Third-party vendor systems:** vendor risk is addressed under a separate process (Phase B, Vendor Risk Management), not as part of the internal ISMS boundary.
- **Real customer or client data:** ABC Enterprise, as modeled, does not operate a live customer-facing production service or process real customer data. This ISMS governs internal corporate operations only.
- **Personally owned devices (BYOD):** not present in the current environment.
- **Physical facility security controls:** not modeled, as the environment is virtualized rather than a physical office deployment.

## 10. Interested Parties (Clause 4.2)

| Interested Party | Relevant Requirement |
|---|---|
| Executive leadership | Risk oversight, accountability for ISMS effectiveness |
| Department employees | Secure, appropriately scoped access to systems required for their role |
| IT / Cybersecurity function | Operational responsibility for implementing and maintaining controls |
| Internal / external auditors | Evidence of control implementation and effectiveness (future — SOC 2, Phase C) |
| Vendors and third parties | Risk assessment prior to onboarding (future — Phase B) |

## 11. Interfaces and Dependencies (Clause 4.3(c))

- The ISMS depends on the underlying VMware Workstation host for the availability of all in-scope virtual infrastructure. Host-level security is outside the direct control of the ISMS and is noted here as an accepted dependency rather than a modeled control.
- Identity infrastructure depends on Microsoft's platform security for Windows Server and Active Directory; patching and platform-level vulnerabilities are tracked but not independently re-engineered.
- The Wazuh SIEM is open-source, community-maintained software; its release and patch cadence is tracked separately as an operational dependency.
- No interfaces with external third-party systems currently exist within the ISMS boundary; this will be revisited once Phase B vendor relationships are formally assessed.

## 12. Justification of Scope Boundaries

The current boundary reflects the organization's actual infrastructure maturity rather than an aspirational target: a single site, no cloud presence, and no external vendor integrations. Bounding the scope this way keeps the ISMS's other artifacts (Risk Register, Statement of Applicability) grounded in controls that genuinely exist and can be evidenced, rather than describing controls for infrastructure that hasn't been built yet. As the technical environment expands — cloud infrastructure under the Cloud Security function, a second site — this scope statement will be formally revised and versioned to match.

## 13. Review and Maintenance

This scope statement will be reviewed and revised upon any of the following triggers:

- Material change to in-scope infrastructure (e.g., cloud environment goes live, London site becomes operational)
- Findings from an internal audit that identify a scope gap
- At minimum, annually

## Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-09-04 | Ravi Puri | Initial scope statement, Phase A |
