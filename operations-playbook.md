# Mandate 1: Deep Operations & Bottleneck Analysis

---

Before a single SOP is drafted, the operational reality of Shukla Surgical Support must be laid bare — not as the company aspires to operate, but as it actually operates today. What follows is a candid synthesis of the business description, technology systems, and the structural fault lines that undercut them. Every recommendation in the playbook that follows is rooted in this analysis.

---

## 1. The Transitional State: Two Systems, One Truth

Shukla Surgical Support is running a production AI phone system while simultaneously building its replacement — a Flutter mobile app at roughly 75% completion. This is the most consequential operational risk the company faces, not because either system is inadequate on its own, but because the transitional period creates a data bifurcation problem.

When both systems are live, incoming requests will arrive through two entirely separate channels: voice calls processed by Claude AI into CSV/Gmail/Google Chat, and form submissions routed through Supabase. There is no middleware, no shared database, and no reconciliation layer connecting these two streams. An operations administrator checking the Supabase dashboard for pending requests will not see the three FedEx label requests that came in by phone that morning. A sales rep who called in a case report has no visibility into whether their submission was captured unless they receive a Gmail notification — which itself is subject to OAuth token expiry failures.

The risk is not theoretical. In surgical logistics, a single missed tray availability request can cascade into a cancelled surgery, a damaged hospital relationship, and a lost contract. During the transition period, the company effectively has two sources of truth and no mechanism to guarantee that either one is complete.

## 2. Notification Blind Spots: The Silent Failure Mode

The mobile app's notification architecture is, at present, nonexistent. Firebase Cloud Messaging has not been implemented. Email notifications from the app are incomplete. Edge Functions — the serverless triggers that would fire on submission creation and status updates — are written but not deployed.

The practical consequence: a sales rep submits an urgent tray availability request through the mobile app at 7:14 AM for an 11:00 AM surgery. The submission enters the Supabase database. Nobody is alerted. The admin opens the dashboard at 9:30 AM during their routine check and sees it. By then, two hours of response time have evaporated. If the tray needs to ship from headquarters, the window may already be closed.

On the phone system side, notifications do fire — Gmail emails and Google Chat webhooks dispatch in parallel. But the phone system has its own fragility: the Gmail OAuth token expiry bug means the first email after token refresh fails silently. The Google Chat webhook is a single endpoint with no retry queue. If Google Chat is momentarily unreachable, that notification is gone.

The combined effect is that no notification channel is reliable. Urgent requests have no guaranteed path to immediate human attention in either system.

## 3. Compliance Exposure: A Government Contractor Without Full HIPAA Armor

Shukla Surgical Support is a government contractor handling surgical logistics — a domain where regulatory compliance is not aspirational but existential. The phone system has made deliberate, well-engineered choices: no patient names, no dates of birth, no SSNs, no MRNs captured in conversation. PHI is excluded by design at the intake layer.

The mobile app does not yet have this discipline formalized in infrastructure. Certificate pinning is absent, meaning man-in-the-middle attacks against the app's API traffic are technically feasible. Audit logging does not exist, meaning there is no forensic trail if a compliance incident occurs. Code obfuscation has not been applied, leaving the app's logic exposed in a decompiled APK. Most critically, there is no Business Associate Agreement with Supabase — the third-party platform storing all submission data.

For a government contractor, the absence of a BAA is not a technical debt item. It is a compliance gap that, if audited, could jeopardize contract eligibility. The phone system's PHI protections are necessary but insufficient if the mobile app — which will eventually become the primary intake channel — does not meet the same standard.

Additionally, FDA Unique Device Identification requirements apply to every tray the company manages. There is no documented UDI tracking process. Trays are identified by type name (Mini, Maxi, Blade, etc.) rather than by unique device identifiers. This is operationally functional today but will not survive a regulatory audit or a customer requiring full chain-of-custody documentation.

## 4. The Testing Void: Zero Coverage as a Deployment Blocker

The mobile app has zero test coverage — no unit tests, no widget tests, no integration tests. Every code change is a blind deployment. The Repository Pattern abstraction that enables future Epicor migration is itself untested, meaning the architectural decision that is supposed to de-risk future migration is currently the opposite: an unverified assumption.

The phone system has tests, which provides a degree of confidence in its behavior. But the mobile app is the company's future — and that future is being built without a safety net. In a surgical logistics context, a regression bug that silently drops a submission or misroutes a FedEx label request is not a minor inconvenience. It is a patient care risk.

Without CI/CD, there is no automated gate preventing broken code from reaching production. Without tests, there is no definition of "broken." The app is being deployed on trust alone.

## 5. Communication Fragmentation: Four Channels, No Unification

Data flows through CSV files (monthly archives), Gmail notifications (per-submission alerts), Google Chat webhooks (real-time team notifications), and a Supabase database (mobile app submissions). These four channels are not connected. There is no single dashboard, report, or query that can answer the question: "How many total requests did we process this week across all channels?"

CSV files are append-only monthly logs. Gmail is a notification mechanism, not a database. Google Chat messages are ephemeral. Supabase is authoritative for mobile app submissions but knows nothing about phone system intake. The result is that operational reporting requires manual aggregation from multiple sources — a process that is error-prone, time-consuming, and fundamentally incompatible with scaling.

## 6. Loaner Set & Consignment Coordination: The Manual Gap

The company manages 22 surgical implant extraction tray types across an inventory that spans consignment sets (pre-positioned with sales reps or at facilities) and headquarters stock (shipped on demand). Tray availability decisions — the single most time-sensitive question in surgical logistics — are being made without an inventory management system.

When a sales rep calls to ask whether a Maxi-Blade tray is available for a Thursday surgery, the answer currently depends on someone's knowledge of where every tray is. There is no database of tray locations. There is no check-in/check-out system. There is no automated conflict detection that would flag two reps requesting the same tray for overlapping dates.

Until Epicor ERP integration provides a proper inventory management layer, tray availability is effectively tracked in a spreadsheet at best, and in someone's head at worst. This is the single largest logistics vulnerability in the business.

## 7. Escalation Gaps: No Protocol for When Things Go Wrong

The phone system has DTMF escalation (press 0 for a human). The mobile app will have status updates. Neither system has a documented escalation protocol for the scenarios that actually keep surgical logistics operators awake at night:

- A tray is missing 12 hours before a scheduled surgery.
- A FedEx shipment is delivered to the wrong facility.
- A facility reports a sterilization concern on a tray that was just used.
- An FDA recall is issued for an instrument in one of the 22 tray types.
- A delivery arrives with a damaged or compromised sterile barrier.

These are not hypothetical scenarios. They are inevitabilities in surgical logistics. Without a documented, rehearsed escalation protocol — with named owners, response time targets, and communication templates — each incident will be handled ad hoc, with outcomes dependent on who happens to answer the phone.

## 8. Single Points of Failure: The CITO Problem

One person — the Chief Information Technology Officer — built both technology systems, maintains both in production, and is the sole holder of institutional knowledge about their architecture, deployment, and failure modes. There is no CI/CD pipeline. There is no monitoring or alerting in production. There is no runbook for what to do when the CITO is unavailable.

If the phone system's Twilio WebSocket connection drops at 2:00 AM and the CITO is unreachable, inbound calls fail silently until someone notices. If the Supabase instance hits a row-level security misconfiguration after an update, submissions may be silently blocked or — worse — exposed. There is no second pair of eyes and no automated system watching for these failures.

This is not a criticism of the CITO's capability — it is the structural reality of a startup where one technically sophisticated person is building everything. The mitigation is not to hire immediately but to document aggressively, automate monitoring, and build systems that fail loudly rather than silently.

---

# Shukla Surgical Support — Operations Playbook

---

# Table of Contents

- **Preamble: Deep Operations & Bottleneck Analysis (Mandate 1)**
- **Title 1: Strategic Foundations**
  - 1.1 Objectives & Scope
  - 1.2 Roles & Responsibilities
  - 1.3 Regulatory & Compliance Framework
- **Title 2: Day-to-Day Execution & SOPs**
  - 2.1 Standard Operating Procedures
  - 2.2 Communication Protocols
- **Title 3: Optimization & Performance**
  - 3.1 Metrics & Dashboards
  - 3.2 Bottleneck Remediation
  - 3.3 Technology Roadmap
  - 3.4 Scaling Playbook
- **Appendices**
  - A. Complete Tray Type Catalog
  - B. Glossary of Surgical Logistics Terminology
  - C. System Architecture Diagrams
  - D. Escalation Contact Matrix Template

---

# Title 1: Strategic Foundations

> *"In the midst of chaos, there is also opportunity."* — Sun Tzu, *The Art of War*

---

## Section 1.1 — Objectives & Scope

### Playbook Objectives

This playbook exists to accomplish four things:

1. **Standardize** every repeatable operation — from processing a PPS Case Report to responding to an FDA recall — so that execution quality does not depend on who is working that day.
2. **Protect** the company's compliance posture across HIPAA, FDA UDI, OSHA, and government contractor obligations by embedding regulatory requirements directly into operational workflows rather than treating them as separate concerns.
3. **Accelerate** incident response by providing pre-built escalation protocols, decision trees, and communication templates for every foreseeable logistics emergency.
4. **Enable scaling** by documenting institutional knowledge that currently resides in individuals' heads, making it transferable to new hires and auditable by external reviewers.

### Scope: What This Playbook Governs

This playbook governs the following operational domains:

- **Surgical tray logistics** — consignment inventory management, loaner set coordination, tray availability tracking, and tray lifecycle management across all 22 tray types.
- **Shipping & delivery** — FedEx label generation, shipment tracking, delivery confirmation, and exception handling for all outbound and return shipments.
- **Case scheduling support** — coordination between sales representatives, facilities, and headquarters to ensure the correct trays arrive at the correct location before each scheduled surgery.
- **Billing operations** — PPS Case Report processing and Bill Only request handling.
- **Technology systems** — operation, monitoring, incident response, and evolution of the AI phone system and PPS mobile application.
- **Compliance** — HIPAA, FDA UDI, and government contractor regulatory obligations as they intersect with daily operations.

### Scope: What This Playbook Does Not Govern

- Clinical use of surgical instruments (governed by hospital protocols and surgeon preference cards).
- Sterile processing and reprocessing (governed by hospital SPD protocols per AAMI ST79; this playbook addresses Shukla Surgical Support's coordination touchpoints with SPDs, not SPD operations themselves).
- Sales strategy, pricing, and contract negotiation.
- Human resources policies, benefits administration, or employment law compliance.
- Financial accounting beyond billing operations directly tied to request processing.

---

## Section 1.2 — Roles & Responsibilities

### Current Roles

**Chief Information Technology Officer (CITO)**
- Owns architecture, development, deployment, and maintenance of all technology systems (phone system, mobile app, future ERP integration).
- Serves as Tier 3 escalation for all technology incidents.
- Manages system access provisioning and revocation.
- Conducts quarterly playbook reviews and updates.
- Maintains compliance documentation for technology systems.
- Serves as interim operations lead until dedicated operations staff is hired.

**Sales Representatives**
- Submit case reports, shipping requests, billing requests, tray availability inquiries, and delivery status checks via the phone system or mobile app.
- Provide accurate, complete information on every submission (surgeon name, facility, tray type, surgery date, shipping details).
- Manage consignment inventory at their assigned facilities — tracking tray locations and reporting discrepancies.
- Escalate urgent requests using the priority toggle (mobile app) or verbal urgency indicator (phone system).
- Do not handle, transmit, or store Protected Health Information beyond what is captured by system-enforced fields.

**Operations Administrators**
- Process all incoming submissions: review, validate, act on, and close requests.
- Manage the admin dashboard: update request statuses, add processing notes, and monitor real-time submission volume.
- Coordinate with FedEx for label generation and shipment scheduling.
- Execute daily startup checklist and end-of-day closeout procedures (see Section 2.1).
- Provision and deprovision user accounts in the mobile app (once admin creation is wired to backend).
- Serve as Tier 1 escalation point for operational issues.

### Future Roles (Scaling Triggers in Section 3.4)

**Sterile Processing Liaison**
- Coordinates with hospital SPDs on tray reprocessing schedules, sterilization documentation, and turnaround time expectations.
- Manages sterilization compliance touchpoints and maintains BI/CI documentation for audit readiness.

**Logistics Coordinator**
- Owns end-to-end shipment management: carrier coordination, route optimization, delivery exception resolution.
- Manages tray inventory database (post-Epicor integration) including check-in/check-out and conflict detection.

**QA/Compliance Officer**
- Owns HIPAA compliance program: risk assessments, BAA management, incident investigation, workforce training.
- Manages FDA UDI compliance: device identifier tracking, GUDID database registration verification, recall response.
- Conducts internal audits against government contractor compliance requirements.

**DevOps Engineer**
- Builds and maintains CI/CD pipelines for mobile app and phone system.
- Implements monitoring and alerting infrastructure (Sentry, Datadog, or equivalent).
- Manages infrastructure-as-code, environment provisioning, and deployment automation.
- Serves as Tier 2 escalation for technology incidents (below CITO).

### RACI Matrix — Six Core Request Types

| Activity | CITO | Sales Rep | Ops Admin | Future: Logistics Coord. | Future: QA/Compliance Officer |
|---|---|---|---|---|---|
| **PPS Case Report** | | | | | |
| Submit case details | I | R | I | — | — |
| Validate & process submission | C | I | R/A | — | I (future) |
| Generate billing record | I | — | R/A | — | I (future) |
| Resolve submission errors | A | R | R | — | — |
| **FedEx Label Request** | | | | | |
| Submit label request | I | R | I | — | — |
| Generate FedEx label | C | — | R/A | R (future) | — |
| Coordinate pickup/dropoff | — | I | R/A | R (future) | — |
| Track shipment to delivery | — | I | R | R/A (future) | — |
| Handle delivery exception | A | I | R | R (future) | I (future) |
| **Bill Only Request** | | | | | |
| Submit bill-only details | I | R | I | — | — |
| Validate consignment set info | — | R | R/A | — | I (future) |
| Process billing record | I | — | R/A | — | I (future) |
| **Tray Availability** | | | | | |
| Submit availability inquiry | I | R | I | — | — |
| Check inventory/location status | C | — | R/A | R (future) | — |
| Confirm availability to rep | — | I | R/A | R (future) | — |
| Flag scheduling conflicts | A | I | R | R (future) | — |
| **Delivery Status** | | | | | |
| Submit status inquiry | I | R | I | — | — |
| Retrieve tracking information | — | — | R/A | R (future) | — |
| Communicate status to rep | — | I | R/A | — | — |
| **Other (Freeform)** | | | | | |
| Submit inquiry | I | R | I | — | — |
| Triage and route to correct process | A | — | R | — | C (future, if compliance-related) |
| Resolve or escalate | A | C | R | — | C (future, if compliance-related) |

**Legend:** R = Responsible (does the work), A = Accountable (owns the outcome), C = Consulted (provides input), I = Informed (kept in the loop).

---

## Section 1.3 — Regulatory & Compliance Framework

### FDA Unique Device Identification (UDI)

Every surgical instrument tray managed by Shukla Surgical Support is a medical device subject to FDA UDI requirements under 21 CFR Part 801, Subpart B. The UDI system requires that each device bear a unique identifier comprising:

- **Device Identifier (DI):** A fixed portion identifying the labeler and device version/model.
- **Production Identifier (PI):** A variable portion that may include lot number, serial number, manufacturing date, and expiration date.

**Current State:** Trays are tracked by type name (e.g., "Mini," "Maxi-Blade") rather than by UDI. This is operationally functional for a 22-tray catalog but creates three risks:

1. **Audit exposure:** A customer or regulator requesting chain-of-custody documentation for a specific device will find no UDI-level tracking.
2. **Recall response delays:** An FDA recall targeting a specific lot or serial number range cannot be matched against the company's inventory without UDI data.
3. **Contract eligibility:** Government and large hospital system contracts increasingly require UDI-based tracking as a procurement condition.

**Required Actions:**
- Catalog all 22 tray types with their corresponding UDI-DI values from the FDA GUDID database.
- Establish a tray-level serial tracking process (to be integrated into Epicor ERP in Phase 6 of the technology roadmap — see Section 3.3).
- In the interim, maintain a spreadsheet mapping each physical tray unit to its type, serial number (if available), current location, and custody status.

### HIPAA Requirements

Shukla Surgical Support does not operate as a Covered Entity (it is not a healthcare provider, health plan, or clearinghouse). However, it may function as a Business Associate if it handles Protected Health Information on behalf of covered entities (hospitals, surgery centers). Even if the company's current data model excludes PHI by design, the proximity to clinical workflows demands a conservative compliance posture — particularly as a government contractor.

**Phone System PHI Protections (Implemented):**
- No patient names, dates of birth, Social Security Numbers, or Medical Record Numbers are captured.
- Conversation transcripts are not stored.
- Structured data extraction captures only: surgeon name, facility name, tray type, surgery date, shipping details, and operational notes.

**Mobile App HIPAA Hardening (Required — See Section 3.3, Phase 2):**

| Requirement | Status | Risk if Unaddressed |
|---|---|---|
| Business Associate Agreement with Supabase | Not executed | Data stored by a third party without contractual HIPAA obligations; audit failure |
| Certificate pinning | Not implemented | API traffic vulnerable to interception on compromised networks |
| Audit logging | Not implemented | No forensic trail for access events; incident investigation impossible |
| Code obfuscation | Not applied | App logic and API endpoints exposed in decompiled binary |
| Encryption at rest | Supabase default (AES-256) | Adequate, but must be verified and documented |
| Encryption in transit | TLS 1.2+ via Supabase | Adequate |
| Access token lifecycle | 15-min access / 8-hr refresh / 5-min lock | Adequate |
| Row-Level Security | Implemented | Adequate — enforces authorization at database level |

**PHI Incident Response:** Any suspected or confirmed PHI exposure triggers the escalation protocol defined in Section 2.2 — HIPAA Incident Escalation.

### Government Contractor Compliance

As a government contractor, Shukla Surgical Support is subject to additional obligations beyond standard commercial healthcare compliance:

- **FAR 52.204-21 (Basic Safeguarding):** Requires safeguarding of Federal Contract Information (FCI) on covered contractor information systems. All systems processing government contract data must meet 15 basic security requirements.
- **DFARS 252.204-7012 (if applicable to DoD contracts):** Requires compliance with NIST SP 800-171 for Controlled Unclassified Information (CUI). This is a significantly higher bar than FAR basic safeguarding.
- **Section 508 Accessibility:** Government-facing technology must meet accessibility standards.

**Required Actions:**
- Determine which FAR/DFARS clauses are flowed down in current contracts.
- Conduct a gap assessment of all technology systems against applicable requirements.
- Document compliance status and remediation plans.

### Chain of Custody Documentation

Surgical instrument chain of custody — the documented trail from manufacturer to OR table and back — is a fundamental requirement for regulatory compliance, liability management, and customer confidence.

**Minimum Chain of Custody Record per Tray Movement:**
- Tray type and identifier (UDI when available)
- Origin location and responsible party
- Destination location and responsible party
- Date and time of transfer
- Shipping carrier and tracking number (if applicable)
- Condition at transfer (sealed, sterile barrier intact, visual inspection passed)
- Receiving confirmation (date, time, receiving party signature or electronic acknowledgment)

**Current State:** Chain of custody is partially captured across CSV files, Gmail notifications, and Supabase submissions — but not in a single, auditable record.

**Required Action:** Establish a unified chain-of-custody log (spreadsheet until Epicor integration) updated at every tray movement. See SOP 2.1.7 — Tray Inventory Reconciliation.

### Sterilization Compliance Coordination

Shukla Surgical Support does not perform sterilization — hospital SPDs do. However, the company has coordination obligations:

- **AAMI ST79 Awareness:** Understand the sterilization cycle (decontamination, inspection, assembly, sterilization, sterile storage) and the time requirements at each stage. A tray arriving at an SPD less than 4 hours before a scheduled surgery may not complete the sterilization cycle in time.
- **Biological Indicator (BI) Compliance:** Facilities run BI tests on every sterilization load. If a BI test fails, all instruments in that load are quarantined. The company must have a protocol for responding to BI failure notifications that affect its trays (see Section 2.2 — Sterilization Concern Escalation).
- **Instructions for Use (IFU):** Every tray type must have IFU documentation provided to hospital SPDs covering cleaning, sterilization parameters (temperature, pressure, exposure time), and inspection criteria.

---

# Title 2: Day-to-Day Execution & SOPs

> *"We are what we repeatedly do. Excellence, then, is not an act, but a habit."* — Will Durant, summarizing Aristotle

---

## Section 2.1 — Standard Operating Procedures

### SOP 2.1.1 — Daily Operational Startup Checklist

Execute every business day before 8:00 AM local time. Each item must be completed and checked off. If any check fails, execute the corresponding remediation step before proceeding.

- [ ] **Phone system health check**
  - Open the health check endpoint (documented in system runbook; if the runbook has not yet been created, request the health check URL from the CITO).
  - Confirm response status is healthy and Claude API connectivity is confirmed.
  - If unhealthy: restart the service and re-check. If restart fails, escalate to CITO (Tier 3 — see Section 2.2).
- [ ] **Supabase dashboard check**
  - Log into the Supabase admin dashboard.
  - Confirm database is responsive and recent submissions are visible.
  - Check for any pending submissions from overnight or prior day that were not completed.
  - If dashboard is unreachable: check Supabase status page; if outage, escalate to CITO.
- [ ] **Gmail notification channel verification**
  - Confirm that the most recent phone system submission generated a Gmail notification.
  - If the last notification is more than 24 hours old and submissions have occurred: the OAuth token may have expired. Escalate to CITO for token refresh.
- [ ] **Google Chat webhook verification**
  - Check the Google Chat space for recent webhook messages from the phone system.
  - If messages are missing for known submissions: the webhook endpoint may be down. Escalate to CITO.
- [ ] **Pending submission review**
  - Review all submissions with status "Pending" across both systems.
  - Prioritize any submissions marked "Urgent."
  - Flag any submission older than 4 business hours in Pending status for immediate processing.
- [ ] **Tray inventory spot check**
  - Review the tray inventory log (spreadsheet or Epicor, when available).
  - Confirm that trays scheduled for shipment today are accounted for and at the expected location.
  - Flag any discrepancies for immediate investigation.
- [ ] **Upcoming surgery calendar review**
  - Review scheduled surgeries for today and tomorrow.
  - Confirm that all required trays are either on-site, in transit with confirmed tracking, or staged for shipment.
  - If any surgery lacks confirmed tray coverage: initiate the Missing Tray Escalation protocol (Section 2.2).

---

### SOP 2.1.2 — Processing a PPS Case Report

**Trigger:** Sales rep submits a PPS Case Report via phone system or mobile app.

**Required fields:** Surgeon name, facility name, tray type, surgery date, case details.

**Steps:**

1. Receive submission via phone system (CSV + Gmail + Google Chat) or mobile app (Supabase dashboard).
2. Validate completeness:
   - All required fields populated.
   - Tray type matches one of the 22 catalog types (see Appendix A).
   - Surgery date is in the past or today (case reports are post-surgery).
   - Facility name is a known account.
3. If any field is missing or inconsistent:
   - Update submission status to "In Progress."
   - Contact the submitting sales rep to obtain corrected information.
   - Document the correction in the submission notes.
4. Cross-reference the tray type and facility against the tray inventory log:
   - Confirm the reported tray was assigned to that facility or rep on the surgery date.
   - If the tray assignment does not match: investigate — this may indicate an unreported tray movement.
5. Generate the billing record:
   - Enter the case report data into the billing spreadsheet (current process: manual entry into the shared billing tracker; future: automated via Epicor integration).
   - Confirm the billing record matches the submission data.
6. Update submission status to "Completed."
7. Log the tray's post-surgery status in the inventory log:
   - If the tray remains at the facility for future cases: update location to facility, status to "consignment — deployed."
   - If the tray is being returned: update status to "in transit — return" and note the expected return date.

**Completion criteria:** Billing record generated, submission closed, inventory log updated.

---

### SOP 2.1.3 — Processing a FedEx Label Request

**Trigger:** Sales rep submits a FedEx Label Request via phone system or mobile app.

**Required fields:** Facility name, tray type, PO number, sender information, recipient information, package weight, shipping priority (Standard / Overnight / Saturday Delivery), return label needed (Yes/No).

**Steps:**

1. Receive and validate submission (same validation pattern as SOP 2.1.2).
2. Determine shipment type:
   - **Outbound (HQ to facility):** Tray is shipping from headquarters inventory.
   - **Transfer (facility to facility):** Tray is shipping between two field locations.
   - **Return (facility to HQ):** Tray is being returned to headquarters.
3. For outbound shipments:
   - Confirm tray availability in headquarters inventory (check inventory log).
   - If tray is unavailable: contact rep to discuss alternatives (different tray type, different date). Update submission status to "In Progress" with notes.
   - If tray is available: proceed to label generation.
4. Generate FedEx label:
   - Log into FedEx Ship Manager (current process: manual via web interface; future: automated via FedEx API integration).
   - Enter sender, recipient, weight, and shipping priority.
   - Select appropriate packaging (instrument-grade shipping case).
   - If return label is requested: generate the return label simultaneously.
5. Transmit label to the appropriate party:
   - Outbound: label goes to HQ shipping personnel.
   - Transfer/Return: label goes to the sales rep or facility contact.
6. Update the tray inventory log:
   - Set tray status to "in transit — outbound/transfer/return."
   - Record tracking number, ship date, expected delivery date.
7. Update submission status to "Completed" with tracking number in notes.
8. If shipping priority is Overnight or Saturday Delivery:
   - Confirm pickup/drop-off time to ensure the shipment meets the carrier's cutoff.
   - Notify the recipient of the expected delivery window.

**Completion criteria:** FedEx label generated and transmitted, tracking number recorded, inventory log updated, submission closed.

**Critical timing note:** For trays needed before surgery, work backward from the surgery date. The tray must arrive at the facility with sufficient time for SPD sterilization processing (minimum 4 hours for standard steam sterilization, longer for ethylene oxide — see Appendix B). Overnight shipment arriving the morning of a same-day surgery is not sufficient unless the facility has confirmed expedited SPD processing.

---

### SOP 2.1.4 — Processing a Bill Only Request

**Trigger:** Sales rep submits a Bill Only Request — the surgery used a consignment set already positioned with the rep or at the facility, so no shipping was involved. Only billing is required.

**Required fields:** Surgeon name, facility name, tray type, surgery date, consignment set identifier (if available), case details.

**Steps:**

1. Receive and validate submission.
2. Confirm the tray type reported matches a consignment set assigned to that rep or facility in the inventory log.
   - If no matching consignment assignment exists: flag as a discrepancy. Contact the rep. This may indicate an unreported tray movement or an incorrect tray type in the submission.
3. Generate the billing record (same process as SOP 2.1.2, Step 5).
4. Confirm tray status in inventory log:
   - Consignment set remains at the facility: no change needed.
   - Consignment set needs return/reprocessing: update status and initiate return logistics (cross-reference SOP 2.1.3 for return label).
5. Update submission status to "Completed."

**Completion criteria:** Billing record generated, consignment assignment verified, submission closed.

---

### SOP 2.1.5 — Processing a Tray Availability Inquiry

**Trigger:** Sales rep inquires whether a specific tray type is available for an upcoming surgery.

**Required fields:** Tray type, facility name, surgery date, surgeon name (optional but useful for preference matching).

**Steps:**

1. Receive the inquiry.
2. Check the tray inventory log for the requested tray type:
   - **Available at HQ:** The tray is in headquarters inventory, not committed to another surgery on the requested date. Proceed to Step 4.
   - **Available as consignment:** A consignment set of the correct type is already at the requesting facility or with the requesting rep. Confirm it is not committed to a conflicting surgery. Proceed to Step 4.
   - **Committed:** All units of the requested tray type are assigned to other surgeries on or near the requested date. Proceed to Step 3.
   - **In transit:** A tray of the correct type is currently in transit. Check expected delivery date against the surgery date. If delivery is expected at least 6 hours before the surgery (allowing for receiving, SPD sterilization, and staging), treat as Available and proceed to Step 4. If the margin is less than 6 hours, treat as Committed and proceed to Step 3 — do not rely on tight delivery windows for surgical cases.
3. If the tray is unavailable:
   - Check if a compatible alternative tray type exists (e.g., a Mini-Maxi when a Mini is unavailable — this depends on surgeon preference and clinical requirements; do not substitute without rep confirmation).
   - Communicate unavailability and alternatives to the rep.
   - Document the unmet request — this is critical data for inventory planning (see Section 3.1, KPI: Case Coverage Rate).
4. If the tray is available:
   - Tentatively reserve the tray for the requested surgery date (mark in inventory log as "reserved — [facility] — [date]").
   - Communicate confirmation to the rep, including any shipping timeline requirements.
   - If the tray needs to ship: initiate FedEx Label Request process (cross-reference SOP 2.1.3).
5. Update submission status to "Completed" with the availability determination in notes.

**Response time target:** Urgent requests — 30 minutes. Normal requests — 2 business hours. (See Section 3.1, KPI: Tray Availability Response Time.)

**Completion criteria:** Availability determined, rep notified, tray reserved if available, submission closed.

---

### SOP 2.1.6 — Processing a Delivery Status Inquiry

**Trigger:** Sales rep inquires about the status of a shipment or order.

**Required fields:** Any identifying information — tracking number, tray type, facility name, expected delivery date, original submission reference.

**Steps:**

1. Receive the inquiry.
2. Identify the shipment:
   - Search by tracking number (if provided) in FedEx tracking.
   - Search by facility/tray type/date in the inventory log and prior submissions.
   - If the shipment cannot be identified: contact the rep for additional details. Check both phone system CSVs and Supabase submissions (during transition period, the request may have originated in either system).
3. Retrieve current delivery status from FedEx tracking.
4. Communicate status to the rep:
   - **In Transit / On Schedule:** Provide expected delivery date and time.
   - **Delivered:** Provide delivery confirmation (date, time, signed by).
   - **Exception (delayed, held, returned to sender):** Initiate Delivery Failure Escalation (see Section 2.2).
5. Update submission status to "Completed" with the tracking status in notes.

**Completion criteria:** Delivery status communicated to rep, submission closed. If exception: escalation initiated per Section 2.2.

---

### SOP 2.1.6a — Processing an Other (Freeform) Request

**Trigger:** Sales rep submits a request that does not fit the five defined request types (PPS Case Report, FedEx Label, Bill Only, Tray Availability, Delivery Status).

**Required fields:** Submitting rep name, description of request, urgency level (Normal/Urgent).

**Steps:**

1. Receive the submission.
2. Read the freeform description and determine whether it maps to an existing request type:
   - If it is actually a PPS Case Report, FedEx Label, Bill Only, Tray Availability, or Delivery Status request submitted under "Other": reclassify it and process using the corresponding SOP (2.1.2–2.1.6). Note the reclassification in the submission notes.
   - If it is genuinely a novel request type: proceed to Step 3.
3. Triage the request:
   - Can it be resolved by the Operations Administrator alone? (e.g., general information question, account inquiry, documentation request) → Resolve directly. Proceed to Step 5.
   - Does it require CITO input? (e.g., technology question, system access issue, process question not covered by this playbook) → Escalate to CITO (Tier 2 — see Section 2.2). Document what was escalated and why.
   - Does it require external coordination? (e.g., manufacturer inquiry, carrier issue outside standard FedEx workflow) → Identify the appropriate external party and initiate contact. Document the outreach.
4. If escalated or pending external response: update submission status to "In Progress" with notes describing the current state and expected next action.
5. Once resolved: document the resolution in the submission notes.
6. Update submission status to "Completed."
7. **Pattern recognition:** If the same type of "Other" request recurs three or more times within a quarter, flag it for the quarterly playbook review (Section 3.4) as a candidate for a new dedicated SOP and request type.

**Response time target:** Same as the urgency level — Urgent: 30 minutes. Normal: 4 business hours.

**Completion criteria:** Request triaged, routed, resolved, and closed. Recurring patterns flagged for SOP creation.

---

### SOP 2.1.7 — Tray Inventory Reconciliation

**Frequency:** Weekly (every Friday) until Epicor integration provides real-time inventory management.

**Purpose:** Ensure the tray inventory log accurately reflects the physical location and status of every tray unit.

**Steps:**

1. Export the current tray inventory log.
2. For each tray unit in the log:
   - **At HQ:** Physically verify the tray is present in headquarters storage. Inspect sterile barrier packaging integrity.
   - **Consignment — deployed:** Request confirmation from the assigned rep via email or app message that the tray is on-site and accounted for. Reps must respond within 24 hours. If more than 10 consignment trays are deployed, use a batch confirmation approach: send each rep a list of their assigned trays and ask them to confirm or flag discrepancies, rather than checking each tray individually.
   - **In transit:** Verify the tracking number shows active movement or delivered status. If delivered, update the log to the destination location.
   - **Reserved:** Confirm the reservation is still valid (surgery not cancelled or rescheduled).
3. For each physical tray at HQ that is not in the log: add it. Investigate why it was missing — this may indicate a return that was not logged.
4. For each log entry with no matching physical tray or confirmation: flag as a discrepancy. Investigate immediately.
5. Update the inventory log with all corrections.
6. Record the reconciliation date and any discrepancies found in the reconciliation history.
7. Report discrepancies to the CITO. Recurring discrepancies on the same tray or the same rep's inventory indicate a process breakdown requiring corrective action.

**Completion criteria:** Inventory log matches physical reality. All discrepancies documented and under investigation.

---

### SOP 2.1.8 — Monthly Reporting & CSV Data Management

**Frequency:** First business day of each month, covering the prior month.

**Steps:**

1. Collect all data sources:
   - Phone system CSV file for the prior month.
   - Supabase submission export for the prior month (filtered by created_at date).
   - FedEx shipping reports for the prior month.
   - Tray inventory reconciliation reports (weekly reports from the prior month).
2. Aggregate into a unified monthly report:
   - Total submissions by type (PPS Case Report, FedEx Label, Bill Only, Tray Availability, Delivery Status, Other).
   - Total submissions by channel (phone system vs. mobile app).
   - Total submissions by sales rep.
   - Average processing time by request type.
   - Urgent request count and average response time.
   - Delivery on-time rate.
   - Tray utilization rate by type (surgeries per tray per month).
   - Inventory discrepancies found during weekly reconciliations.
3. Archive the phone system CSV file:
   - Rename to `YYYY-MM-phone-submissions.csv`.
   - Store in the designated archive location.
   - Verify the new month's CSV file has been initialized by the phone system.
4. Review KPIs against targets (see Section 3.1). Flag any KPI that missed its target for discussion in the next operational review.
5. Distribute the monthly report to all stakeholders per the distribution list.

---

### SOP 2.1.9 — New User Onboarding

**Trigger:** A new sales rep or operations administrator joins the company and needs system access.

**Steps for Mobile App Access:**

1. Collect required information: full name, email address, phone number, role (sales rep or admin).
2. Create user account in Supabase Auth (currently: manual via Supabase dashboard; future: via admin UI once wired to backend — see Section 3.3, Phase 1).
3. Assign appropriate role:
   - Sales rep: standard user role with access to submission forms and own submission history.
   - Admin: admin role with access to all submissions, status management, and user provisioning.
4. Configure Row-Level Security assignment to ensure the user sees only what their role permits.
5. Send the new user their credentials and a link to download the mobile app.
6. Walk through the app with the new user:
   - How to submit each of the six request types.
   - How to use the priority toggle for urgent requests.
   - How to review submission status and history.
   - What to do if the app is unavailable (fall back to the phone system).

**Steps for Phone System Access:**

1. The phone system does not require individual user accounts — it is accessible via the company's inbound phone number.
2. Provide the new user with:
   - The inbound phone number.
   - Instructions on how to interact with the AI system (speak naturally, provide requested information, press 0 to escalate to a human).
   - A list of what information to have ready before calling (surgeon name, facility, tray type, surgery date, etc.).

**Steps for Admin Dashboard Access:**

1. Grant Supabase dashboard access (for operations administrators only).
2. Walk through the dashboard:
   - How to view and filter submissions by status, type, and date.
   - How to update submission status and add notes.
   - How to export data.

**Completion criteria:** User can successfully submit a test request through the mobile app and/or phone system. Admin can successfully view and update a submission on the dashboard.

---

### SOP 2.1.10 — System Incident Response

**Trigger:** Any technology system experiences an outage, degraded performance, or data integrity issue.

**Incident Classification:**

| Severity | Definition | Response Time | Examples |
|---|---|---|---|
| **SEV-1 (Critical)** | Complete system outage affecting all users; data loss or corruption; PHI exposure | Immediate (within 15 minutes) | Phone system down, Supabase database unreachable, suspected PHI breach |
| **SEV-2 (Major)** | Partial outage or severe degradation affecting multiple users | Within 1 hour | Gmail notifications failing, mobile app login broken, WebSocket instability |
| **SEV-3 (Minor)** | Degraded functionality affecting individual users or non-critical features | Within 4 business hours | Single user login issue, Google Chat webhook intermittent, slow dashboard queries |
| **SEV-4 (Low)** | Cosmetic issues or minor inconveniences | Next business day | UI rendering glitch, non-critical log errors, documentation gap |

**Incident Response Steps:**

1. **Detect:** Incident is detected via daily startup checklist (SOP 2.1.1), user report, or monitoring alert (when implemented — see Section 3.3, Phase 5).
2. **Classify:** Assign severity per the table above.
3. **Communicate:** Notify affected users that the issue is known and being worked.
   - SEV-1/SEV-2: Notify all operations staff and affected sales reps immediately via Google Chat and email.
   - SEV-3/SEV-4: Notify affected individuals directly.
4. **Investigate:** Identify root cause.
   - Check system logs (phone system: structured JSON logs; Supabase: dashboard logs).
   - Check external service status pages (Twilio, Supabase, FedEx API, Google Workspace).
   - If the incident involves the phone system or mobile app code: escalate to CITO (Tier 3).
5. **Mitigate:** Apply a temporary fix or workaround to restore service.
   - If the phone system is down: all reps should be notified to use the mobile app (or vice versa).
   - If both systems are down: activate the manual fallback — reps email submissions directly to the operations admin inbox.
6. **Resolve:** Apply a permanent fix.
7. **Document:** Record the incident in the incident log:
   - Date and time of detection.
   - Severity classification.
   - Root cause.
   - Impact (number of users affected, submissions delayed, surgeries impacted).
   - Resolution steps.
   - Time to resolution.
   - Preventive measures to avoid recurrence.
8. **Review:** SEV-1 and SEV-2 incidents require a post-incident review within 48 hours. Identify process or technology improvements and add them to the appropriate roadmap (Section 3.3).

**Manual Fallback Procedure (Both Systems Down):**

When both the phone system and mobile app are unavailable:

1. Notify all sales reps via group text or email: "Systems are temporarily down. Submit requests by emailing [operations admin inbox] with subject line: [Request Type] — [Urgent/Normal] — [Facility Name]."
2. Operations admin processes email submissions manually using the same validation and processing steps as the standard SOPs.
3. When systems are restored: enter all manually processed submissions into the appropriate system for record-keeping and reporting continuity.

---

### SOP 2.1.11 — End-of-Day Operational Closeout

Execute every business day before end of shift.

- [ ] **Review all submissions processed today.** Confirm all are in "Completed" or "In Progress" (with documented reason) status.
- [ ] **Flag any Pending submissions.** No submission should remain in Pending status at end of day. If it does: either process it or escalate with documented reason.
- [ ] **Verify all shipments.** Confirm that all FedEx labels generated today resulted in actual shipments (tracking numbers show "Picked Up" or "In Transit" status).
- [ ] **Update tray inventory log.** Ensure all tray movements from the day are reflected.
- [ ] **Review tomorrow's surgery calendar.** Confirm tray coverage for all scheduled surgeries. Escalate any gaps immediately (see Section 2.2 — Missing Tray Escalation).
- [ ] **Check notification channels.** Confirm Gmail and Google Chat notifications are functioning (no backlog of unsent notifications).
- [ ] **Log operational notes.** Record any anomalies, process issues, or observations from the day that should be addressed or reviewed.

---

## Section 2.2 — Communication Protocols

### Escalation Tier Structure

| Tier | Owner | Scope | Contact Method | Response Time Target |
|---|---|---|---|---|
| **Tier 1** | Operations Administrator | Routine operational issues, submission processing questions, standard logistics coordination | Google Chat, email | Within 2 business hours |
| **Tier 2** | CITO (interim; future: DevOps Engineer for tech, Logistics Coordinator for ops) | Technology issues not resolved by restart, complex logistics problems, cross-system data issues | Phone call + Google Chat | Within 1 hour |
| **Tier 3** | CITO | System outages, data integrity issues, compliance incidents, architectural decisions | Phone call (immediate) + email (documentation) | Within 15 minutes for SEV-1; within 1 hour for SEV-2 |
| **Tier 4** | External (vendor support, legal counsel, regulatory bodies) | Twilio/Supabase/FedEx vendor escalations, legal/compliance advisory, FDA reporting | Per vendor SLA | Per vendor SLA |

### Escalation Protocol: Missing Surgical Tray Before Scheduled Surgery

**Trigger:** A scheduled surgery is within 24 hours and the required tray is not confirmed on-site or in transit with a delivery time that allows for sterilization.

**Severity:** SEV-1 — this is a patient care risk and a customer relationship risk.

**Steps:**

1. **Confirm the gap.** Verify with the sales rep and facility contact that the tray is genuinely missing — not in SPD processing, not in an alternate storage location, not checked in under a different name.
2. **Check all inventory sources:**
   - Tray inventory log: where does the log say this tray is?
   - FedEx tracking: is there an active shipment that includes this tray?
   - Contact other reps: is the tray at another facility and available for emergency redeployment?
3. **If a tray can be sourced:**
   - Generate an emergency FedEx Overnight/Saturday Delivery label (cross-reference SOP 2.1.3).
   - Confirm with the destination facility's SPD that they can process the tray through sterilization in time for the surgery.
   - Notify the sales rep and surgeon's office of the updated delivery timeline.
4. **If no tray can be sourced:**
   - Escalate to CITO immediately (Tier 3).
   - Notify the sales rep. The rep must notify the surgeon's office and facility to discuss options: reschedule, use hospital-owned alternatives, or contact the manufacturer for emergency loaner.
   - Document the failure in the incident log with full root cause analysis.
5. **Post-incident:** Conduct a review within 48 hours. Determine why the gap occurred and implement preventive measures (inventory process improvement, earlier availability checks, buffer stock).

---

### Escalation Protocol: Delivery Failure

**Trigger:** A FedEx shipment is delayed, misdelivered, returned to sender, or arrives with packaging damage.

**Steps:**

1. **Assess impact:**
   - Is this shipment needed for a scheduled surgery? If yes, assess surgery timeline and apply Missing Tray Escalation (above) if necessary.
   - Is the shipment a routine return or transfer? If yes, proceed with standard resolution.
2. **Contact FedEx:**
   - For misdelivery: initiate a FedEx trace and redirect request.
   - For damage: document the damage (photos if possible), initiate a FedEx claim, and assess whether the tray contents are compromised.
   - For delay: obtain updated ETA and communicate to all affected parties.
3. **If tray contents may be compromised** (damaged sterile barrier, visible contamination, temperature excursion):
   - Do NOT send the tray to surgery. It must go through full reprocessing (decontamination and re-sterilization) at an SPD.
   - If this delays a surgery: apply Missing Tray Escalation.
4. **Document** the delivery failure in the incident log and the tray's chain of custody record.

---

### Escalation Protocol: Urgent Request Outside Business Hours

**Trigger:** An urgent request is submitted when no operations administrator is on duty.

**Current state:** There is no after-hours monitoring. The phone system is always on, but submissions generated after hours sit in the queue until the next business day.

**Interim protocol:**

1. The phone system's Google Chat webhook delivers notifications to the operations channel. Any team member monitoring the channel after hours can flag an urgent message.
2. For truly time-critical requests (surgery within 12 hours), the sales rep should contact the CITO directly by phone (the CITO's direct number is in the Escalation Contact Matrix — Appendix D).
3. The CITO can process the request manually or delegate to an available team member.

**Future state:** Push notifications in the mobile app (Phase 1 of technology roadmap) will enable on-call alerting. Until then, the after-hours process depends on human monitoring of the Google Chat channel.

---

### Escalation Protocol: Technology System Outage

**Trigger:** The phone system, mobile app, Supabase, or a critical dependency (Twilio, FedEx API, Google Workspace) is down.

**Steps:** Follow SOP 2.1.10 — System Incident Response, applying the appropriate severity classification. Key additions for outage-specific escalation:

1. **Phone system outage:**
   - Twilio status page: check for platform-wide issues.
   - Restart the service. If it recovers: SEV-2. Monitor for recurrence.
   - If it does not recover: SEV-1. All inbound calls will fail. Notify all reps to use the mobile app or email fallback.
   - Escalate to CITO (Tier 3).
2. **Supabase outage:**
   - Check Supabase status page.
   - The mobile app will be non-functional for submissions and dashboard access.
   - Notify all reps to use the phone system.
   - Escalate to CITO (Tier 3).
3. **Dual outage (phone + mobile app):**
   - Activate manual fallback (SOP 2.1.10 — Manual Fallback Procedure).
   - SEV-1 regardless of cause.

---

### Escalation Protocol: HIPAA Incident / Potential PHI Exposure

**Trigger:** Any suspected or confirmed unauthorized access to, disclosure of, or loss of Protected Health Information.

**This protocol is mandatory and non-discretionary. When in doubt, escalate.**

**Steps:**

1. **Contain:** Immediately isolate the affected system, account, or data. If a device is compromised, disconnect it from the network. If an account is compromised, disable it.
2. **Document:** Record every known fact:
   - What data may have been exposed?
   - How many individuals are potentially affected?
   - How was the incident discovered?
   - What is the date and time of the suspected exposure?
   - Who has been notified?
3. **Escalate to CITO (Tier 3)** immediately, regardless of time of day.
4. **Escalate to legal counsel (Tier 4)** within 24 hours.
5. **Assess breach notification obligations:**
   - Under HIPAA, a breach affecting 500+ individuals requires notification to HHS within 60 days and media notification.
   - A breach affecting fewer than 500 individuals requires annual HHS notification.
   - All breaches require individual notification to affected persons.
   - As a government contractor, additional reporting obligations may apply per contract terms.
6. **Remediate:** Fix the vulnerability or process failure that caused the exposure.
7. **Post-incident review:** Conduct a full review within 72 hours. Update this playbook, technology configurations, and training materials as needed.

---

### Escalation Protocol: Sterilization Concern

**Trigger:** A facility reports a sterilization concern involving a Shukla Surgical Support tray — examples include a failed BI test on a load containing the company's instruments, visible contamination, compromised sterile barrier, or instruments returned from surgery without proper decontamination.

**Steps:**

1. **Quarantine:** The tray must not be used until the concern is resolved. Communicate this clearly to the facility and the assigned sales rep.
2. **Gather information:**
   - Which tray type and identifier?
   - What is the nature of the concern (BI failure, visual contamination, barrier breach)?
   - Was the tray used in a surgery before the concern was identified? If so, which surgery?
   - What is the facility's SPD assessment?
3. **If the tray was used in a surgery after the sterilization failure:**
   - This is a patient safety issue. The facility's risk management and infection control teams must be notified (this is the facility's responsibility, but confirm it has happened).
   - Document the event thoroughly.
   - Escalate to CITO (Tier 3) and legal counsel (Tier 4).
4. **If the tray was caught before use:**
   - The tray must go through complete reprocessing (full decontamination, inspection, and re-sterilization per AAMI ST79).
   - If a surgery is affected: apply Missing Tray Escalation to source an alternative.
5. **Root cause analysis:** Determine whether the sterilization failure was:
   - A facility SPD issue (their process, their equipment) — document and monitor but do not intervene in their operations.
   - A tray condition issue (instruments arrived dirty, packaging was compromised in transit) — this is a Shukla Surgical Support process failure. Investigate the chain of custody and fix the gap.
6. **Document** in the incident log with full detail. Sterilization incidents are a compliance-sensitive category and must be readily retrievable for audit.

---

### Escalation Protocol: Instrument Recall or FDA Safety Alert

**Trigger:** The FDA issues a recall, safety alert, or corrective action notice affecting any instrument in the 22 tray types managed by Shukla Surgical Support.

**Steps:**

1. **Identify affected trays:**
   - Cross-reference the recall notice (specific device identifier, lot number, serial number range) against the tray inventory log.
   - If UDI-level tracking is in place: query by UDI-DI and PI.
   - If UDI tracking is not yet in place: identify by tray type and contact the manufacturer for lot/serial information.
2. **Quarantine all affected trays.** Regardless of location (HQ, consignment, in transit), affected trays must be removed from service immediately.
   - At HQ: physically segregate and label.
   - At facilities: notify the rep and facility to quarantine. Issue a return label if the manufacturer requires physical return.
   - In transit: intercept if possible; flag for quarantine upon delivery.
3. **Notify all affected parties:**
   - Sales reps with affected trays in their territory.
   - Facilities where affected trays are deployed.
   - Internal operations staff.
4. **Follow manufacturer recall instructions:** Some recalls require return, some require inspection and recertification, some require destruction. Comply exactly.
5. **Assess impact on scheduled surgeries.** If quarantined trays were reserved for upcoming surgeries, apply Missing Tray Escalation to source replacements.
6. **Document comprehensively:** Recall response documentation must include the recall notice, affected inventory list, actions taken, completion dates, and confirmation of compliance.
7. **Report to CITO (Tier 3)** for documentation and potential contract notification requirements.

---

# Title 3: Optimization & Performance

> *"However beautiful the strategy, you should occasionally look at the results."* — Attributed to Winston Churchill

---

## Section 3.1 — Metrics & Dashboards

### Operational KPIs

| KPI | Definition | Target | Measurement Frequency | Data Source |
|---|---|---|---|---|
| Submission Processing Time | Elapsed time from submission creation to status "Completed," by request type | PPS Case Report: < 4 hrs; FedEx Label: < 2 hrs; Bill Only: < 4 hrs; Tray Availability: < 2 hrs (normal), < 30 min (urgent); Delivery Status: < 1 hr; Other: < 4 hrs | Weekly aggregate, monthly trend | Supabase timestamps + CSV timestamps |
| On-Time Delivery Rate | Percentage of shipped trays delivered by the promised date. See SOP 2.1.3 (FedEx Label processing) and SOP 2.1.11 (daily shipment verification) | >= 97% | Monthly | FedEx tracking data |
| Case Coverage Rate | Percentage of scheduled surgeries where the required tray was confirmed on-site and sterilization-ready before the procedure. See SOP 2.1.5 (Tray Availability) and SOP 2.1.7 (Reconciliation) | 100% (target); >= 98% (minimum acceptable) | Monthly | Surgery calendar vs. delivery/availability confirmations |
| Tray Availability Response Time | Elapsed time from availability inquiry to confirmed answer to the rep | Normal: < 2 hrs; Urgent: < 30 min | Weekly | Submission timestamps |
| Urgent Request Response Time | Elapsed time from urgent submission to first action taken | < 30 min during business hours; < 2 hrs after hours | Weekly | Submission timestamps + action logs |
| Request Volume by Type | Count of submissions by type, by rep, by time period | Trend tracking (no fixed target) | Weekly / Monthly | CSV + Supabase |
| Inventory Discrepancy Rate | Number of discrepancies found during weekly tray reconciliation | 0 (target); < 2 per week (acceptable) | Weekly | Reconciliation reports (SOP 2.1.7) |
| Unmet Tray Demand | Number of tray availability requests that could not be fulfilled | Trend tracking — decreasing month over month | Monthly | Submission records (SOP 2.1.5, Step 3) |

### Technology KPIs

| KPI | Definition | Target | Measurement Frequency | Data Source |
|---|---|---|---|---|
| Phone System Uptime | Percentage of time the AI phone system is operational and accepting calls. See SOP 2.1.1 (daily health check) and SOP 2.1.10 (incident response) | >= 99.5% | Monthly | Health check logs / monitoring (when implemented) |
| Call Success Rate | Percentage of inbound calls that complete without error (no dropped calls, no unhandled exceptions) | >= 95% | Monthly | Phone system logs |
| Mobile App Adoption Rate | Percentage of total submissions received via mobile app vs. phone system | Increasing month-over-month; target > 70% within 6 months of full app launch | Monthly | Supabase count vs. CSV count |
| Notification Delivery Success Rate | Percentage of triggered notifications (email, Google Chat, push) that are confirmed delivered | >= 99% | Monthly | Notification logs |
| Mean Time to Resolve (MTTR) — System Incidents | Average time from incident detection to resolution, by severity | SEV-1: < 1 hr; SEV-2: < 4 hrs; SEV-3: < 1 business day; SEV-4: < 1 week | Per-incident, monthly aggregate | Incident log (SOP 2.1.10) |
| Test Coverage | Percentage of mobile app codebase covered by automated tests | 0% -> 30% (30 days), -> 50% (60 days), -> 70% (90 days), -> 80%+ (ongoing). See Section 3.2, Bottleneck 4 | Per-release | Test coverage tool output |
| Deployment Frequency | Number of production deployments per month | Increasing as CI/CD matures; target: on-demand deployment capability | Monthly | Deployment log |

### Compliance KPIs

| KPI | Definition | Target | Measurement Frequency | Data Source |
|---|---|---|---|---|
| HIPAA Incident Count | Number of confirmed or suspected PHI exposures | 0 | Monthly | Incident log |
| Audit Log Completeness | Percentage of system access events captured in audit logs (mobile app) | 100% (after Phase 2 implementation) | Quarterly | Audit log analysis |
| PHI Exposure Events | Number of events where PHI was transmitted, stored, or displayed outside of authorized channels | 0 | Monthly | Incident log + system review |
| UDI Tracking Compliance | Percentage of managed trays with documented UDI-DI in the inventory system | 100% (after Epicor integration); interim target: 100% of tray *types* cataloged with UDI-DI | Quarterly | Inventory log |
| Government Contractor Compliance Checklist | Percentage of applicable FAR/DFARS requirements with documented compliance. The checklist itself must be derived from the contract clause flow-down analysis described in Section 1.3 — Government Contractor Compliance. Until that analysis is complete, this KPI is unmeasurable; completing the analysis is a prerequisite tracked as a Week 1 deliverable | 100% | Quarterly | Compliance assessment |
| Chain of Custody Completeness | Percentage of tray movements with full chain-of-custody documentation | >= 95% | Monthly | Chain of custody log vs. tray movement records |

---

## Section 3.2 — Bottleneck Remediation

### Bottleneck 1: Data Bifurcation During System Transition

**Root cause:** The phone system and mobile app write to entirely separate data stores (CSV/Gmail vs. Supabase) with no synchronization or unified view.

**Operational impact:** Operations administrators must check two systems for every workflow. Submissions can be missed, double-processed, or inconsistently tracked. Monthly reporting requires manual aggregation, introducing error and consuming 4–6 hours monthly.

**Solution:**

1. **Immediate (Week 1):** Establish a daily cross-system reconciliation checklist as part of SOP 2.1.1 (Daily Startup) and SOP 2.1.11 (End-of-Day Closeout). Explicitly require checking both data sources.
2. **30-day target:** Build a lightweight integration that copies phone system submissions into Supabase as they occur. This can be an Edge Function triggered by the phone system's webhook that writes a record to a `phone_submissions` table in Supabase. The admin dashboard then becomes the single source of truth.
3. **90-day target:** Deprecate CSV files as a primary data store. CSVs become an export/archive format generated from Supabase, not a parallel system.

**Resolution KPI:** Percentage of total submissions visible in a single dashboard (target: 100%).

---

### Bottleneck 2: Notification Blind Spots

**Root cause:** Mobile app lacks push notifications (FCM), email notifications (Gmail API), and deployed Edge Functions. Phone system has OAuth token expiry and webhook fragility.

**Operational impact:** Urgent requests sit unnoticed for hours. The 30-minute urgent response SLA is unachievable without reliable real-time notifications.

**Solution:**

1. **Immediate (Week 1):** Implement a manual workaround — operations admin checks the Supabase dashboard every 30 minutes during business hours for new urgent submissions.
2. **Immediate (Week 1):** Fix the phone system's Gmail OAuth token refresh bug (add token freshness check before each send attempt with automatic refresh).
3. **30-day target:** Deploy the `on-submission-created` Edge Function with email notification. This is written but not deployed — deploy it with monitoring.
4. **60-day target:** Implement Firebase Cloud Messaging for push notifications on urgent submissions.
5. **90-day target:** Add retry queues for all notification channels (Gmail, Google Chat, FCM) to handle transient delivery failures.

**Resolution KPI:** Notification Delivery Success Rate >= 99%. Urgent Request Response Time < 30 minutes.

---

### Bottleneck 3: HIPAA Compliance Gaps in Mobile App

**Root cause:** Mobile app was built for functionality first; compliance hardening was deferred. No BAA with Supabase, no certificate pinning, no audit logging, no code obfuscation.

**Operational impact:** A government contractor operating a system that processes healthcare-adjacent data without fundamental HIPAA safeguards. An audit or incident could result in contract loss, fines, or reputational damage. The risk is not proportional to the actual data exposure (which is minimal by design) — it is proportional to the inability to prove compliance.

**Solution:**

1. **Immediate (Week 1):** Execute a Supabase BAA. Supabase offers a BAA on their Pro plan and above. This is paperwork, not engineering — it should be completed immediately.
2. **30-day target:** Implement audit logging. Every authentication event, data access, and data modification in the mobile app should be logged with timestamp, user ID, action, and affected record.
3. **60-day target:** Implement certificate pinning in the Flutter app to prevent MITM attacks.
4. **60-day target:** Apply code obfuscation to production builds.
5. **90-day target:** Conduct a formal HIPAA risk assessment covering both technology systems.

**Resolution KPI:** Audit Log Completeness = 100%. Government Contractor Compliance Checklist = 100%.

---

### Bottleneck 4: Zero Test Coverage in Mobile App

**Root cause:** The app was built rapidly to reach functional parity with the phone system. Testing was deprioritized in favor of feature completion.

**Operational impact:** Every deployment is a gamble. A regression in the submission flow could silently break data capture. The Repository Pattern abstraction — the foundation of the future Epicor migration — is unverified. Confidence in the app's reliability is based entirely on manual testing and user reports.

**Solution:**

1. **Immediate (Week 1):** Write tests for the most critical path — the submission flow from form entry through Supabase write and confirmation screen. This alone covers the highest-risk functionality.
2. **30-day target:** Achieve 30% test coverage. Prioritize: submission flow, authentication, role-based access, status updates.
3. **60-day target:** Achieve 50% test coverage. Add widget tests for all form components and validation logic.
4. **90-day target:** Achieve 70% test coverage. Add integration tests that run against a Supabase test environment.
5. **Ongoing:** No new feature merges without accompanying tests (enforce via CI/CD pipeline when available — see Bottleneck 5).

**Resolution KPI:** Test Coverage percentage (target: 80%+).

---

### Bottleneck 5: No CI/CD Pipeline

**Root cause:** Single developer, no team workflow requiring automated gates, rapid iteration prioritized over process.

**Operational impact:** No automated testing gate before deployment. No standardized build process. Deployment depends on the CITO's workstation and manual steps. If the CITO is unavailable, no one can deploy — even for a critical fix.

**Solution:**

1. **30-day target:** Set up a basic CI pipeline (GitHub Actions or equivalent) that runs linter and available tests on every push. Even with minimal tests, this establishes the habit and infrastructure.
2. **60-day target:** Add automated build steps for iOS and Android. Builds that fail tests do not produce artifacts.
3. **90-day target:** Implement CD — automated deployment to TestFlight and Play Store internal testing tracks on merge to main.
4. **Future roadmap:** Add deployment to production with manual approval gate.

**Resolution KPI:** Deployment Frequency (on-demand capability). Deployment Success Rate >= 99%.

---

### Bottleneck 6: No Tray Inventory Management System

**Root cause:** Epicor ERP integration is on the future roadmap. Until then, tray locations and availability are tracked in a spreadsheet at best, and in people's heads at worst.

**Operational impact:** Tray availability decisions — the most time-sensitive workflow in the business — depend on manual lookups and institutional memory. Double-booking a tray (two surgeries, same tray, overlapping dates) is possible and undetectable until someone notices. Inventory discrepancies compound silently between weekly reconciliations.

**Solution:**

1. **Immediate (Week 1):** Formalize the tray inventory spreadsheet with required columns: tray ID, type, UDI-DI (when available), current location, status (available / reserved / in transit / consignment-deployed / maintenance), assigned rep/facility, last reconciliation date.
2. **Immediate (Week 1):** Add a "Reservations" tab that maps tray IDs to surgery dates and facilities. Check this tab during every tray availability inquiry (SOP 2.1.5).
3. **30-day target:** Build a simple tray management view into the Supabase database. A `trays` table with the fields above, plus a `reservations` table with foreign keys to trays and submissions. This gives the admin dashboard real-time inventory visibility.
4. **90-day target:** Add conflict detection — a database constraint or Edge Function that prevents reserving a tray that is already reserved for an overlapping date.
5. **Phase 6 (future):** Migrate to Epicor ERP for full inventory management with the Repository Pattern abstraction enabling a clean backend swap.

**Resolution KPI:** Inventory Discrepancy Rate = 0. Case Coverage Rate >= 98%.

---

### Bottleneck 7: Undocumented Escalation Protocols

**Root cause:** The company has been small enough that escalation meant "call the CITO." This does not scale and leaves no audit trail.

**Operational impact:** Each emergency is handled ad hoc. Response quality depends on who is available and what they remember. Repeat incidents may be handled inconsistently. There is no post-incident review process, so the same failures recur.

**Solution:**

1. **Immediate (this playbook):** The escalation protocols in Section 2.2 are the solution. They are now documented.
2. **30-day target:** Conduct a tabletop exercise for each SEV-1 scenario (missing tray, dual system outage, PHI incident). Walk through the protocol with all current staff. Identify gaps and update.
3. **Quarterly:** Review and update escalation protocols based on incidents that occurred during the quarter. Add new scenarios as they are identified.

**Resolution KPI:** MTTR for SEV-1 incidents < 1 hour. Incident documentation completeness = 100%.

---

### Bottleneck 8: Single Point of Failure — CITO Dependency

**Root cause:** One person holds all technical knowledge, all system access, and all deployment capability.

**Operational impact:** If the CITO is unavailable for any reason — illness, travel, personal emergency — all technology incident response, deployment, and system modification capability is zero. This is the single largest organizational vulnerability — an existential risk for a company whose operations run on technology.

**Solution:**

1. **Immediate (Week 1):** Create a system runbook documenting: how to restart the phone system, how to check Supabase health, how to access logs, how to execute the manual fallback procedure, and critical credentials (stored in a shared password manager, not a personal account).
2. **Immediate (Week 1):** Ensure at least one other person (operations admin) has read access to system dashboards and logs. They do not need to fix issues — they need to diagnose severity and communicate status.
3. **30-day target:** Document the phone system and mobile app architectures in sufficient detail that a competent developer could diagnose and fix common issues (see Appendix C for architecture overview).
4. **90-day target:** Cross-train one person on basic deployment procedures (restart services, roll back a deployment, apply a hotfix).
5. **Future (when hiring — see Section 3.4):** Hire a DevOps Engineer as the first technical hire after the CITO, specifically to eliminate this single point of failure.

**Resolution KPI:** Percentage of critical system operations that can be performed by at least two people (target: 100%).

---

## Section 3.3 — Technology Roadmap

| Phase | Focus | Key Deliverables | Timeline | Dependencies |
|---|---|---|---|---|
| **Phase 1** | Deploy Edge Functions & Notifications | Deploy `on-submission-created`, `on-status-updated`, `create-user` Edge Functions; implement email notifications; wire admin user creation UI to backend | Weeks 1–4 | None |
| **Phase 2** | HIPAA Hardening | Execute Supabase BAA; implement audit logging; add certificate pinning; apply code obfuscation; conduct risk assessment | Weeks 2–8 | BAA: none. Technical items: after Phase 1 stabilizes |
| **Phase 3** | Test Coverage Campaign | Write unit, widget, and integration tests; achieve 50%+ coverage; establish testing standards for new code | Weeks 4–12 | Phase 1 (stable codebase to test against) |
| **Phase 4** | CI/CD Pipeline | Set up GitHub Actions (or equivalent); automated lint, test, build on push; automated deployment to TestFlight / Play Store internal track | Weeks 8–14 | Phase 3 (tests to run in CI) |
| **Phase 5** | Monitoring & Alerting | Integrate Sentry (or equivalent) for error tracking; set up uptime monitoring for phone system and Supabase; configure alerting to on-call channel | Weeks 10–16 | Phase 4 (deployment infrastructure to instrument) |
| **Phase 6** | Epicor ERP Integration Planning | Design integration architecture; map Repository Pattern abstractions to Epicor APIs; build tray inventory management module; pilot with subset of tray types | Months 4–8 | Phase 1–5 complete; Epicor environment provisioned |
| **Phase 7** | Phone-to-App Transition | Increase mobile app adoption to >70%; implement feature parity gaps; establish phone system as backup-only channel; eventual decommission | Months 6–12 | Phase 1–5 complete; mobile app proven stable |

### Known Phone System Bugs — Remediation Plan

| Bug | Impact | Fix | Phase |
|---|---|---|---|
| Double speech on tool use | Caller hears concatenated pre-tool text and follow-up; confusing UX | Suppress pre-tool message when tool call is imminent, or add silence break between messages | Phase 1 |
| WebSocket hang after escalation | Session stays in `active_sessions` after DTMF transfer; memory leak | Clean up session on escalation event; add session timeout watchdog | Phase 1 |
| Gmail OAuth token expiry | First email after token expiry fails silently | Add token freshness check with automatic refresh before each send | Phase 1 (immediate) |
| Filler message race condition | "One moment please" plays immediately before real response | Add minimum delay threshold; suppress filler if response arrives within threshold | Phase 1 |
| Escalation email failures not recorded | Admin error history endpoint is incomplete | Write escalation failures to the same error history table | Phase 1 |
| Health check concurrent Claude pings | Multiple simultaneous health checks all ping Claude API | Add mutex/lock to health check; serve cached result for concurrent requests | Phase 1 |

---

## Section 3.4 — Scaling Playbook

### Hiring Triggers

| Role | Hire When... | Leading Indicators |
|---|---|---|
| **Operations Administrator** (first non-CITO hire) | Total weekly submissions exceed 100, OR the CITO is spending >50% of time on submission processing rather than technology development | Submission volume trend, CITO time allocation |
| **DevOps Engineer** | Mobile app is in production with real users, CI/CD pipeline needs ongoing maintenance, monitoring needs active management | Phase 4–5 completion, incident volume, deployment frequency needs |
| **Logistics Coordinator** | Total weekly shipments exceed 50, OR delivery exception rate exceeds 3%, OR tray inventory exceeds 50 units | Shipment volume, on-time delivery rate, inventory discrepancy rate |
| **Sterile Processing Liaison** | The company serves 10+ facilities, OR sterilization-related incidents occur more than once per quarter | Facility count, sterilization incident frequency |
| **QA/Compliance Officer** | A government contract requires formal compliance certification, OR the company handles data that meets the HIPAA definition of PHI | Contract requirements, data classification assessment |

### Playbook Evolution

**Quarterly Review Cadence:**

- **Schedule:** First week of each calendar quarter (January, April, July, October). Block 2–3 hours.
- **Participants:** CITO (required), all Operations Administrators (required), one Sales Rep representative (recommended for field perspective). As the team grows, add the QA/Compliance Officer and Logistics Coordinator.
- **Review inputs:**
  - Incident log from the prior quarter (all SEV-1 through SEV-4 incidents).
  - Monthly KPI reports (3 months of data for trend analysis).
  - New technology deployments or system changes since last review.
  - New contracts or customer requirements that affect operations.
  - Staffing changes (new hires, departures, role changes).
  - Any "Other" request patterns flagged by SOP 2.1.6a for potential new SOP creation.
- **Review process:**
  1. Walk through each KPI that missed its target. For each: identify root cause, determine if the target is unrealistic or if the process needs improvement, and decide on corrective action.
  2. Review all incident post-mortems. Confirm that every recommended playbook update from a post-mortem was actually implemented. If not, implement it now or document why it was deferred.
  3. Review each SOP for accuracy against current operational reality. Flag any SOP that describes a process that no longer matches how work is actually done.
  4. Review the technology roadmap (Section 3.3) and update phase timelines based on actual progress.
  5. Assess hiring triggers (Section 3.4) against current leading indicators.
- **Review outputs:** Updated SOPs, new escalation protocols, revised KPI targets, archived obsolete procedures, updated technology roadmap timelines. All changes recorded in the Change Log at the end of this document.
- **Deliverable:** A written quarterly review summary (1–2 pages) distributed to all staff within one week of the review meeting.

**How to Update SOPs When New Systems Come Online:**
1. When a new system or feature is deployed (e.g., FCM push notifications, Epicor inventory module), identify all SOPs that reference the affected workflow.
2. Draft updated SOP steps that incorporate the new system.
3. Run the updated SOP through a tabletop exercise with the team.
4. Publish the update with a change log entry noting: what changed, why, and the effective date.
5. Retire any interim/manual workaround steps that the new system replaces.

**Incorporating Lessons Learned:**
- After every SEV-1 or SEV-2 incident post-mortem, ask: "Does this incident reveal a gap in the playbook?"
- If yes: draft the SOP update or new escalation protocol within one week of the post-mortem.
- Track playbook updates in a change log at the end of this document. Each entry includes: date, section updated, reason, and author.

---

# Appendices

---

## Appendix A — Complete Tray Type Catalog

| # | Tray Type | Description |
|---|---|---|
| 1 | Mini | Small extraction instrument set |
| 2 | Maxi | Large extraction instrument set |
| 3 | Mini-Maxi | Combined small and large extraction set |
| 4 | Blade | Blade-specific extraction instruments |
| 5 | Maxi-Blade | Large extraction set with blade instruments |
| 6 | Shoulder-Blade | Shoulder-specific with blade instruments |
| 7 | Shoulder-Mini | Shoulder-specific with small extraction set |
| 8 | Modular Hip | Modular hip implant extraction set |
| 9 | Fem Stem | Femoral stem extraction instruments |
| 10 | MIS Fem Stem | Minimally invasive femoral stem extraction set |
| 11 | Long Fem Stem | Long femoral stem extraction instruments |
| 12 | ETO Fem Stem | Ethylene oxide-compatible femoral stem set |
| 13 | Copter | Full Copter extraction instrument set |
| 14 | Copter Half | Partial Copter extraction set |
| 15 | Universal | General-purpose extraction instrument set |
| 16 | Cerclage | Cerclage wire/cable instruments |
| 17 | Cable | Cable system extraction instruments |
| 18 | Shoulder | Full shoulder extraction instrument set |
| 19 | Cup | Acetabular cup extraction instruments |
| 20 | Cup Rim | Acetabular cup rim extraction instruments |
| 21 | Cannulated | Cannulated screw extraction instruments |
| 22 | Bone Screw | Bone screw extraction instruments |

**Note on ETO Fem Stem:** This tray requires ethylene oxide (EtO) sterilization, which has a significantly longer sterilization cycle (12–16 hours minimum, including aeration) compared to standard steam sterilization (30–60 minutes). When scheduling this tray, ensure the destination facility has EtO sterilization capability and adequate lead time. Steam sterilization is not an acceptable substitute for this tray type.

---

## Appendix B — Glossary of Surgical Logistics Terminology

| Term | Definition |
|---|---|
| **ASC** | Ambulatory Surgery Center — an outpatient surgical facility. Typically smaller than a hospital, with faster instrument turnaround requirements. |
| **BI (Biological Indicator)** | A test system containing viable microorganisms used to verify the effectiveness of a sterilization process. Spore tests are the gold standard. |
| **Bill Only** | A billing transaction for a surgery that used a consignment set already on-site, requiring no shipping logistics — only a billing record. |
| **Case Cart** | A cart assembled with all instruments, implants, and supplies needed for a specific surgical case. Assembled by SPD based on the surgeon's preference card. |
| **Chain of Custody** | The documented trail of possession for a medical device from origin to destination and back. Required for regulatory compliance and liability management. |
| **CI (Chemical Indicator)** | A device that monitors one or more sterilization process parameters (time, temperature, steam presence) through a chemical or physical change. Less definitive than BIs. |
| **Consignment** | Surgical instruments placed at a facility or with a sales rep on a semi-permanent basis, owned by the manufacturer/distributor, available for use without per-case shipping. |
| **Decontamination** | The process of removing or destroying pathogenic microorganisms and other contaminants from used surgical instruments. First step in the reprocessing cycle. |
| **DPM (Defects Per Million)** | A quality metric measuring the rate of defective outcomes per million opportunities. Used in surgical logistics to track case cart accuracy and delivery precision. |
| **DTMF** | Dual-Tone Multi-Frequency — the tones generated by pressing keys on a telephone keypad. Used in the phone system for escalation (press 0 to transfer). |
| **EtO / ETO** | Ethylene Oxide — a gas sterilization method used for heat-sensitive instruments. Requires a long cycle (12–16 hours including aeration) and specialized equipment. |
| **FAR** | Federal Acquisition Regulation — the primary regulation governing federal government procurement. Contains cybersecurity and information safeguarding clauses for contractors. |
| **FCOTS** | First Case On-Time Start — a hospital KPI measuring whether the first surgery of the day begins at the scheduled time. Directly affected by instrument availability. |
| **GUDID** | Global Unique Device Identification Database — the FDA's database of UDI information for medical devices. Publicly searchable at accessgudid.nlm.nih.gov. |
| **HIPAA** | Health Insurance Portability and Accountability Act — federal law establishing requirements for protecting health information privacy and security. |
| **IFU** | Instructions for Use — manufacturer-provided documentation specifying how a medical device should be cleaned, sterilized, maintained, and used. |
| **Loaner Set** | Surgical instruments temporarily provided to a facility for a specific case, then returned to the owner after use. Distinct from consignment, which is semi-permanent. |
| **MRN** | Medical Record Number — a patient identifier assigned by a healthcare facility. Classified as PHI under HIPAA. |
| **OSHA** | Occupational Safety and Health Administration — federal agency governing workplace safety, including bloodborne pathogen exposure standards relevant to surgical instrument handling. |
| **PHI** | Protected Health Information — individually identifiable health information subject to HIPAA protections. Includes names, dates, SSNs, MRNs, and 14 other identifier categories. |
| **Preference Card** | A document maintained by a hospital listing a specific surgeon's preferred instruments, implants, and supplies for a specific procedure type. |
| **RACI** | Responsible, Accountable, Consulted, Informed — a matrix for clarifying roles and responsibilities for processes and decisions. |
| **RLS** | Row-Level Security — a database feature (used in Supabase/PostgreSQL) that restricts which rows a given user can access, enforcing authorization at the data layer. |
| **SPD** | Sterile Processing Department — the hospital department responsible for decontamination, inspection, assembly, sterilization, and sterile storage of reusable surgical instruments. |
| **Sterile Barrier** | The packaging that maintains the sterility of sterilized instruments until the point of use. Compromised barriers (tears, moisture, seal failures) render the contents non-sterile. |
| **Tray** | A contained set of surgical instruments organized and sterilized together for a specific procedure or instrument family. |
| **UDI** | Unique Device Identification — an FDA system requiring medical devices to bear a unique identifier for tracking, recall, and adverse event reporting purposes. |

---

## Appendix C — System Architecture Diagrams

### Phone System Architecture (AI Phone Automation)

```
                    ┌──────────────┐
                    │  Inbound Call │
                    │  (Sales Rep)  │
                    └──────┬───────┘
                           │
                           ▼
                    ┌──────────────┐
                    │    Twilio     │
                    │  Voice + CR   │
                    │ (ConvRelay)  │
                    └──────┬───────┘
                           │ WebSocket
                           ▼
                    ┌──────────────┐
                    │   FastAPI     │
                    │  Python 3.13  │
                    │   Server      │
                    └──────┬───────┘
                           │
                    ┌──────┴──────┐
                    │  Claude AI   │
                    │   (Haiku)    │
                    │  tool_use    │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
       ┌───────────┐ ┌──────────┐ ┌──────────────┐
       │  Monthly   │ │  Gmail   │ │ Google Chat   │
       │  CSV File  │ │  OAuth2  │ │   Webhook     │
       │ (Archive)  │ │ (Notify) │ │  (Real-time)  │
       └───────────┘ └──────────┘ └──────────────┘

    DTMF "0" ──→ Twilio <redirect> ──→ Human Agent

    Key characteristics:
    - Stateful WebSocket sessions per call
    - Structured JSON logging
    - Exponential backoff retry on API failures
    - 30-second graceful shutdown with session drain
    - PHI excluded by design (no patient identifiers captured)
```

### Mobile App Architecture (PPS Mobile Application)

```
    ┌────────────────────────────────────────────────┐
    │              Flutter Mobile App                  │
    │          (iOS + Android, Dart)                    │
    │                                                  │
    │  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
    │  │ Submission│  │  Admin   │  │   Auth Flow   │  │
    │  │   Forms   │  │Dashboard │  │  (Login/Lock) │  │
    │  │ (6 types) │  │(Statuses)│  │               │  │
    │  └────┬─────┘  └────┬─────┘  └──────┬───────┘  │
    │       │              │               │           │
    │       └──────────┬───┴───────────────┘           │
    │                  │                               │
    │          ┌───────┴────────┐                      │
    │          │  Repository    │ ◄── Abstraction layer │
    │          │   Pattern      │     (enables future   │
    │          │                │      Epicor swap)     │
    │          └───────┬────────┘                      │
    └──────────────────┼──────────────────────────────┘
                       │
                       ▼
              ┌────────────────┐
              │    Supabase     │
              │                │
              │  ┌──────────┐  │
              │  │PostgreSQL │  │  ◄── Row-Level Security
              │  │  Database │  │
              │  └──────────┘  │
              │  ┌──────────┐  │
              │  │   Auth    │  │  ◄── 15-min access tokens
              │  │          │  │      8-hr refresh tokens
              │  └──────────┘  │
              │  ┌──────────┐  │
              │  │ Realtime  │  │  ◄── Live dashboard updates
              │  │          │  │
              │  └──────────┘  │
              │  ┌──────────┐  │
              │  │   Edge    │  │  ◄── Written, NOT deployed:
              │  │ Functions │  │      on-submission-created
              │  │          │  │      on-status-updated
              │  └──────────┘  │      create-user
              └────────────────┘

    NOT YET IMPLEMENTED:
    - Firebase Cloud Messaging (push notifications)
    - Gmail API integration (email notifications)
    - Admin user creation backend wiring
    - Test coverage (unit, widget, integration)
    - CI/CD pipeline
    - Certificate pinning
    - Audit logging
    - Code obfuscation
```

---

## Appendix D — Escalation Contact Matrix Template

Complete this matrix with actual names, phone numbers, and email addresses. Store securely and update whenever personnel changes occur. Distribute to all operations staff.

| Role | Name | Phone (Primary) | Phone (Secondary) | Email | Google Chat Handle | Availability | Escalation Tier |
|---|---|---|---|---|---|---|---|
| CITO | __________ | __________ | __________ | __________ | __________ | 24/7 for SEV-1 | Tier 2, 3 |
| Operations Admin | __________ | __________ | __________ | __________ | __________ | Business hours | Tier 1 |
| Operations Admin (Backup) | __________ | __________ | __________ | __________ | __________ | Business hours | Tier 1 |
| Twilio Support | N/A | N/A | N/A | support@twilio.com | N/A | Per Twilio SLA | Tier 4 |
| Supabase Support | N/A | N/A | N/A | support@supabase.io | N/A | Per Supabase SLA | Tier 4 |
| FedEx Account Rep | __________ | __________ | N/A | __________ | N/A | Business hours | Tier 4 |
| Legal Counsel | __________ | __________ | __________ | __________ | N/A | As needed | Tier 4 |
| [Future] DevOps Engineer | __________ | __________ | __________ | __________ | __________ | Business hours + on-call | Tier 2 |
| [Future] Logistics Coordinator | __________ | __________ | __________ | __________ | __________ | Business hours | Tier 1, 2 |
| [Future] QA/Compliance Officer | __________ | __________ | __________ | __________ | __________ | Business hours | Consulted |

**Emergency Escalation Quick Reference:**
- **Missing tray before surgery:** Call CITO immediately → Section 2.2, Missing Tray Protocol
- **Suspected PHI breach:** Call CITO immediately → Section 2.2, HIPAA Incident Protocol
- **Both systems down:** Email fallback → SOP 2.1.10, Manual Fallback Procedure
- **Sterilization concern:** Quarantine tray → Section 2.2, Sterilization Concern Protocol
- **FDA recall:** Quarantine affected inventory → Section 2.2, Recall Protocol

---

*Shukla Surgical Support — Operations Playbook v1.0*
*Effective Date: ___________ (fill upon ratification by CITO)*
*Next Scheduled Review: ___________ (first day of the calendar quarter following the effective date)*
*Author: Chief Information Technology Officer*

---

**Change Log**

| Date | Section | Change Description | Author |
|---|---|---|---|
| __________ | All | Initial playbook creation | CITO |
