# Digima Web Solutions Inc. — Privacy Approval & Internal Deployment Checklist

**Project:** Digima Messenger CRM Privacy Center  
**Branch:** `revision/privacy-compliance`  
**Status:** Pre-deployment & Meta App Review preparation — **do not deploy publicly or merge without approval**

---

## 1. Verified Company Details & Sources

| Detail | Value | Source |
| --- | --- | --- |
| **Responsible company** | Digima Web Solutions Inc. (Philippines) | CEO-confirmed; `https://digimaweb.solutions/` |
| **Incorporation & legality** | Incorporated June 29, 2016; SEC-registered | `https://digimaweb.solutions/about-us` |
| **Official privacy contact** | Karl Landicho, Chief Executive Officer | CEO-confirmed |
| **Approved privacy email** | `Carlinfotech@gmail.com` | CEO-confirmed |
| **Published office address** | 216 Tres Hermanas Bldg., Brgy. Sta. Cruz, Quezon Avenue, Quezon City, Philippines *(published office address; not represented as registered legal address)* | `https://digimaweb.solutions/contact-us` |
| **Published telephone** | `7215-0767` (Mobile: `0917-831-0244` / `0939-932-0422`) | `https://digimaweb.solutions/contact-us` |
| **Corporate email** | `ceo@digimaweb.solutions` | `https://digimaweb.solutions/contact-us` |
| **CRM infrastructure** | UpCloud (`SG-SIN1`, Singapore) | CEO-confirmed; `https://upcloud.com/terms-of-service/`, `https://upcloud.com/security-privacy/` |
| **Government request policy** | Review validity, challenge unlawful requests, minimize disclosure, document responses | CEO-confirmed |

---

## 2. Essential Unresolved Legal & Operational Decisions

Only the essential decisions below remain open for company approval before general production launch:

1. **Registered legal address & DPO confirmation:** Confirm whether the published Quezon City office address matches the registered SEC/BIR legal address, and confirm whether CEO Karl Landicho also serves as formal Data Protection Officer (or name a separate DPO).
2. **Retention schedule:** Approve specific retention periods (or objective criteria) for Messenger inquiry records, attachments, employee profiles, and activity/security logs.
3. **Deletion turnaround SLA & backup expiration:** Approve a realistic deletion response target (for example, 30 days after identity verification) and confirm how long deleted records persist in backups before automatic expiration.
4. **Employee personal data deletion workflow:** Define the operational procedure for deleting or anonymizing an employee/tester's personal data upon request (noting that disabling an account only revokes access and sessions).
5. **Final publication sign-off & effective date:** Approve the Privacy Center text, set an effective date, and authorize removing the pre-deployment notice banner for production launch.

---

## 3. Proposed Retention & Deletion Policy (Draft for Approval)

> **Status:** *PROPOSED — NOT YET ADOPTED OR PUBLISHED.*

- **Review / Testing Phase:** Test Messenger inquiries and participant records on the single demonstration Page are retained only for the duration of Meta App Review testing and cleared upon post-review teardown.
- **Customer Inquiry Records (Proposed for Production):** Retain Messenger conversation records and inquiry details only as long as needed to handle the inquiry and any resulting business engagement, or up to a company-approved maximum period after last activity, unless longer retention is required by law.
- **System & Security Logs (Proposed for Production):** Retain authentication, activity, and erasure audit logs only for a company-approved security/compliance period.
- **Deletion Requests:** Verified email requests sent to `Carlinfotech@gmail.com` are processed by deleting or anonymizing eligible CRM records (messages, attachments, customer profile, internal notes) and logging the erasure event. Backups expire on their normal rotation cycle and are not restored for routine use.
- **Employee Access vs. Deletion:** Disabling an employee CRM account immediately revokes login access and sessions; complete personal data deletion for former employees/testers requires a separate verified request and record-removal step.

---

## 4. Internal Deployment & Infrastructure Checklist

*(Kept internal — not exposed as operational promises in the public Privacy Center until verified in production.)*

- [ ] Confirm UpCloud `SG-SIN1` server hardening, SSH/firewall restrictions, and PostgreSQL access controls.
- [ ] Confirm UpCloud / PostgreSQL backup encryption status, passphrase storage, and exact backup retention days.
- [ ] Confirm formal incident-response and Philippine National Privacy Commission (NPC) breach-notification runbook.
- [ ] Verify demonstration Page written authorization and confirm whether `business_management` is required for `/me/accounts`.
- [ ] Verify public HTTPS reachability of the Privacy Center URLs before entering them in Meta App Dashboard.
