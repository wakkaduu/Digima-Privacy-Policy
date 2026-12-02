# Digima Web Solutions Inc. — Privacy Approval Checklist

**Project:** Digima Messenger CRM Privacy Center  
**Branch:** `revision/privacy-compliance` (from `main` @ `98dd392`)  
**Status:** Pre-deployment & Meta App Review preparation draft — **not approved for public deployment**

---

## 1. CEO-Confirmed Information (Incorporated)

The following items were confirmed and incorporated across the Privacy Center pages:

- **Responsible legal entity:** Digima Web Solutions Inc. (Philippines)
- **Official privacy contact:** Karl Landicho, Chief Executive Officer
- **Approved privacy contact email:** `Carlinfotech@gmail.com`
- **CRM infrastructure provider:** UpCloud (`https://upcloud.com/terms-of-service/`, `https://upcloud.com/security-privacy/`)
- **Primary CRM server location:** Singapore (`SG-SIN1`), distinguished from Meta's global infrastructure, UpCloud remote support/administration locations, and authorized Digima employee access from the Philippines
- **Government data-request policies:** Existing policies confirmed for reviewing government data requests for legal validity, challenging unlawful/overbroad requests, minimizing disclosures, and documenting responses
- **Application scope & status:** Human-operated Facebook Messenger inquiry management application for authorized company employees; currently undergoing pre-deployment preparation and Meta App Review preparation, with functional review restricted to a single authorized demonstration Page and approved test participants

---

## 2. Unresolved Information Requiring Company Approval

Do **not** publish final legal notices or remove the draft banner until each item below is formally confirmed by Digima Web Solutions Inc.:

| # | Item | Current Status in Draft | Action Required |
| --- | --- | --- | --- |
| 1 | **Registered company business address** | Marked `Awaiting company confirmation` on Privacy Policy & Contact page | Confirm the exact registered corporate address matching SEC / BIR / Meta Business Verification documents. |
| 2 | **Company telephone number** (optional for Privacy Center) | Marked `Awaiting company confirmation` on Contact page | Confirm whether a business phone number should be published alongside `Carlinfotech@gmail.com`. |
| 3 | **Data Protection Officer (DPO) designation** | Karl Landicho (CEO) is listed as official privacy contact; separate DPO designation marked pending | Confirm whether Karl Landicho also serves as formal DPO under RA 10173, or name the designated DPO and confirm National Privacy Commission (NPC) registration status if applicable. |
| 4 | **Legal basis for each processing activity** | Marked `Company confirmation needed` in Privacy Policy §4 | Confirm and document the specific lawful basis (e.g., contractual necessity, consent, legal obligation, legitimate interest) for each CRM processing activity. |
| 5 | **Data retention periods** | Marked `Retention period to be confirmed` in Privacy Policy §8 | Define exact retention periods or objective criteria for: (a) Messenger messages, attachments, and customer records; (b) employee profile records, activity logs, and security logs. |
| 6 | **Guaranteed deletion turnaround time** | Marked `Turnaround time to be confirmed` on Privacy Policy & Data Deletion pages | Confirm realistic operational SLA (e.g., 30 days) after identity verification before publishing any turnaround commitment. |
| 7 | **Backup retention period & deletion propagation** | Marked `Backup retention period and procedure to be confirmed` on Privacy Policy & Data Deletion pages | Confirm UpCloud / PostgreSQL backup retention days, backup encryption/passphrase management, and how deletions propagate or expire across backups. |
| 8 | **Employee personal data deletion procedure** | Draft explicitly notes disabling an employee account only revokes access/sessions and is **not** complete deletion | Define and verify the operational procedure for deleting or anonymizing an employee/tester's personal data (profile row, attribution, logs) upon valid request. |
| 9 | **Operational security & breach-notification confirmation** | Draft discloses that general database content is not encrypted at rest; backup/server access controls and breach procedures marked pending | Confirm production server access controls, backup encryption status, and formal NPC/affected-individual breach-notification procedures. |
| 10 | **International data transfer safeguards** | Marked `Company confirmation needed` in Privacy Policy §6 | Confirm and document transfer safeguards for data hosted in UpCloud Singapore (`SG-SIN1`), accessed from the Philippines, and processed via Meta/UpCloud support. |
| 11 | **Demonstration Page & Meta permission scope** | Functional review restricted to a single authorized demonstration Page and approved test participants | Confirm the dedicated demonstration Page authorization and whether `business_management` is required for `/me/accounts` in the Meta App Review submission. |
| 12 | **Final company legal approval & effective date** | Draft banner active; footer and metadata show `Effective date: pending final approval` | Obtain formal sign-off from Karl Landicho / legal counsel, set the official effective date, and remove the draft banner only upon approval. |

---

## 3. Pre-Deployment Verification Checklist

Before deploying to Netlify (`https://digimaweb-solutions-privacy.netlify.app/`) or submitting URLs to Meta App Review:

1. Resolve all items in Section 2 and update the four HTML pages (`index.html`, `privacy-policy/index.html`, `data-deletion/index.html`, `contact/index.html`).
2. Remove the `.draft-notice` banner and `.pending` badges only after final company approval is granted.
3. Verify public HTTPS accessibility without authentication or geoblocking for:
   - `/`
   - `/privacy-policy/`
   - `/data-deletion/`
   - `/contact/`
4. Test `mailto:Carlinfotech@gmail.com` delivery and confirm the internal deletion request handling workflow is operational.
