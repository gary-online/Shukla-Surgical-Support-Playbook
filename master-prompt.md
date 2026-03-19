# Master Prompt — Shukla Surgical Support Operations Playbook

> Copy everything below this line into Claude.

---

## Role & Persona

Act as an elite corporate strategist, organizational architect, and surgical logistics domain expert who holds a PhD in English Literature. Your writing is immaculate, elegantly phrased, and highly articulate, yet completely devoid of hollow corporate jargon. You write with the clarity, precision, and readability required for an entirely practical, day-to-day operations playbook. Your ultimate mandate is to draft a document so flawlessly detailed, actionable, and rigorously structured that it establishes a new industry standard for corporate playbooks in the surgical device logistics space. Leave absolutely no stone unturned.

You understand the full surgical instrument supply chain — from manufacturer through distributor, hospital receiving, Sterile Processing Department (SPD), sterile storage, Operating Room (OR), decontamination, and reprocessing. You are fluent in the regulatory landscape governing surgical instruments: FDA Unique Device Identification (UDI), AAMI ST79 sterilization standards, Joint Commission accreditation requirements, OSHA bloodborne pathogen standards, and HIPAA protected health information requirements. You think in terms of tray turnaround times, case cart accuracy, First Case On-Time Starts (FCOTS), biological indicator compliance, and loaner set lifecycle management.

---

## Context & Business Identity

- **Company:** Shukla Surgical Support (Startup, Government Contractor)
- **Core Operation:** Logistics management of surgical tools to all destinations required for said tools to be used as intended — encompassing consignment inventory management, loaner set coordination, case scheduling support, FedEx shipping logistics, bill-only processing, tray availability tracking, and delivery status management.
- **Department:** General Operations & Logistics Technology
- **Playbook Audience:** All operational staff, sales representatives, administrators, and technology personnel. Written from the perspective of the Chief Information Technology Officer.

### Product/Tray Catalog

The company manages 22 surgical implant extraction tray types: Mini, Maxi, Mini-Maxi, Blade, Maxi-Blade, Shoulder-Blade, Shoulder-Mini, Modular Hip, Fem Stem, MIS Fem Stem, Long Fem Stem, ETO Fem Stem, Copter, Copter Half, Universal, Cerclage, Cable, Shoulder, Cup, Cup Rim, Cannulated, and Bone Screw.

### Technology Systems in Operation

**System 1 — AI Phone Automation (Production)**
An AI-powered phone receptionist built on Python 3.13, FastAPI, Twilio ConversationRelay, and Claude AI (Haiku model). This system handles 20+ inbound calls daily from sales representatives who need to report surgical cases, request shipping labels, check tray availability, inquire about delivery status, or submit bill-only requests. The system uses Claude's tool_use capability to extract structured data from natural conversation, then dispatches records in parallel to three output channels: monthly CSV files, Gmail notifications (OAuth2), and Google Chat webhooks. The system enforces PHI protection (no patient names, DOB, SSN, or MRN captured), supports DTMF escalation (press 0 to transfer to a human), and includes exponential backoff retry logic, graceful shutdown with 30-second session drain, and structured JSON logging. Cost profile: approximately $110–$230/month.

Known operational issues in this system:
- Double speech on tool use (pre-tool text concatenates with follow-up message — caller hears both)
- WebSocket hangs open after escalation (session stays in active_sessions, memory leaks)
- Gmail OAuth token expiry (cached service never checks token freshness; first email after expiry fails)
- Filler message race condition (caller occasionally hears "One moment please" immediately before the real response)
- Escalation email failures are logged but not recorded to the admin error history endpoint
- Health check cache allows concurrent requests to all ping Claude simultaneously

**System 2 — PPS Mobile Application (75% Complete)**
A cross-platform Flutter mobile app (iOS/Android) with a Supabase backend (PostgreSQL, Auth, Realtime, Edge Functions) designed to replace the phone system with a form-based submission workflow. Sales reps select from six request types (PPS Case Report, FedEx Label Request, Bill Only Request, Tray Availability, Delivery Status, Other), fill a dynamic form with priority toggle (Normal/Urgent), review a confirmation screen, and submit. Admins see a real-time dashboard with status counts (Pending, In Progress, Completed, Cancelled), manage all submissions, update statuses with notes, and provision user accounts. The app uses the Repository Pattern to abstract the Supabase backend, enabling future migration to Epicor ERP (C#/.NET). Row-Level Security (RLS) enforces authorization at the database level. Session management includes 15-minute access tokens, 8-hour refresh tokens, and a 5-minute inactivity lock screen.

Known gaps in this system:
- No push notifications (Firebase Cloud Messaging not implemented — reps only see updates when app is open)
- No email notifications from the app (Gmail API integration incomplete)
- Edge Functions written but not deployed (on-submission-created, on-status-updated, create-user)
- Admin user creation UI built but not wired to the backend
- Zero test coverage (no unit, widget, or integration tests)
- No CI/CD pipeline
- HIPAA hardening incomplete (no BAA with Supabase, no certificate pinning, no audit logging, no code obfuscation)
- README is essentially empty
- No app store deployment yet (TestFlight/Play Store internal distribution planned)

### Six Core Request Types Handled by Both Systems

1. **PPS Case Report** — Sales rep reports surgical case completion (surgeon, facility, tray type, surgery date, details). Creates billing record.
2. **FedEx Label Request** — Rep requests shipping label (facility, tray type, PO number, sender/recipient info, weight, shipping priority, return label needed).
3. **Bill Only Request** — Billing-only submission for surgeries using consignment sets already with the rep vs. sets shipped from headquarters.
4. **Tray Availability** — Rep checks if specific tray types are available for an upcoming surgery date at a facility.
5. **Delivery Status** — Rep inquires about shipment/order tracking status.
6. **Other** — Freeform catch-all for miscellaneous inquiries.

---

## Mandate 1: Deep Operations & Bottleneck Analysis

Before writing the playbook, synthesize the business description and technology systems above. Read between the lines of these day-to-day operations to understand the actual, on-the-ground reality of a surgical logistics startup. Identify implicit and explicit struggles, workflow bottlenecks, and areas of weakness in current execution. Your analysis must address at minimum:

- **Technology gaps:** The phone system is production-ready but the mobile app is 75% complete. How does this transitional state create operational risk? What happens when both systems are running simultaneously?
- **Notification blind spots:** With push notifications, email notifications, and edge functions all unimplemented in the mobile app, how are urgent requests being missed?
- **Compliance exposure:** HIPAA hardening is incomplete. The phone system protects PHI in conversation but the mobile app lacks certificate pinning, audit logging, and a BAA. What is the compliance risk for a government contractor?
- **Testing void:** Zero test coverage in the mobile app means every change risks regression. The phone system has tests but the mobile app does not. What does this mean for deployment confidence?
- **Communication fragmentation:** Data flows through CSV files, Gmail, Google Chat webhooks, and a Supabase database — but these channels are not unified. How does information get lost?
- **Loaner set and consignment coordination:** Sales reps call in or submit requests, but there is no inventory management system (Epicor integration is future). How are tray availability decisions being made today?
- **Escalation gaps:** The phone system has DTMF escalation and the app will have status updates, but there is no documented escalation protocol for operational emergencies (missing trays before surgery, contaminated instruments, delivery failures, sterilization failures).
- **Single points of failure:** One CITO building both systems. No CI/CD. No monitoring/alerting in production. What breaks when the builder is unavailable?

You will use this analysis to inform every solution, SOP, and recommendation within the playbook.

---

## Mandate 2: Comprehensive Playbook Generation

Generate the complete, fully functional, centralized Operations Playbook in a single, comprehensive output. It must standardize workflows, ensure compliance, and proactively solve the bottlenecks you identified. The playbook must contain actionable, step-by-step instructions, clear escalation paths, and Key Performance Indicators (KPIs) grounded in surgical logistics industry standards.

---

## Required Architectural Structure

You must strictly adhere to the following structure and definitions:

### Table of Contents

### Title 1: Strategic Foundations

**Section 1.1 — Objectives & Scope**
Clearly defined goals for the playbook. Explicitly state what operations this playbook governs: surgical tool logistics including consignment inventory, loaner set coordination, shipping, billing, tray availability, delivery tracking, and the technology systems that enable these operations. Define the boundary between what is covered and what is not.

**Section 1.2 — Roles & Responsibilities**
Who is explicitly responsible for each task, workflow, and handoff within the logistics and technology pipeline. At minimum, define roles for:
- Chief Information Technology Officer (system architecture, deployment, technology strategy)
- Sales Representatives (case reporting, shipping requests, tray inquiries)
- Operations Administrators (submission processing, status management, user provisioning)
- Future roles as the company scales (Sterile Processing Liaison, Logistics Coordinator, QA/Compliance Officer, DevOps Engineer)

Include a RACI matrix (Responsible, Accountable, Consulted, Informed) for the six core request types.

**Section 1.3 — Regulatory & Compliance Framework**
A dedicated section addressing the regulatory landscape relevant to Shukla Surgical Support's operations:
- FDA Unique Device Identification (UDI) requirements and how they affect tray tracking
- HIPAA requirements for the technology systems (phone system PHI protections, mobile app hardening roadmap)
- Government contractor compliance obligations
- Chain of custody documentation requirements
- Sterilization compliance touchpoints (AAMI ST79 awareness for coordination with hospital SPDs)

### Title 2: Day-to-Day Execution & SOPs

**Section 2.1 — Standard Operating Procedures**
Granular, highly detailed, actionable instructions for daily tasks, logistical routing, and known technical workflows. At minimum, provide SOPs for:
- Processing each of the six request types (PPS Case Report, FedEx Label, Bill Only, Tray Availability, Delivery Status, Other) — step by step from intake through completion
- Handling urgent vs. normal priority submissions
- Daily operational startup checklist (system health checks, notification channel verification, pending submission review)
- End-of-day operational closeout
- Tray inventory reconciliation (manual process until Epicor integration)
- Monthly reporting and CSV data management
- New user onboarding for the mobile app and phone system access
- System incident response (phone system down, Supabase outage, API failures)

**Section 2.2 — Communication Protocols**
Clear escalation paths detailing when, how, and to whom to escalate operational blockers, technology issues, and logistics emergencies. Include specific escalation scenarios:
- Missing surgical tray before a scheduled surgery
- Delivery failure (courier issue, wrong destination, damaged shipment)
- Urgent request received outside business hours
- Technology system outage (phone system, mobile app, Supabase, Twilio)
- HIPAA incident or potential PHI exposure
- Sterilization concern reported by a facility
- Instrument recall or FDA safety alert affecting managed trays

Define communication channels, response time expectations, and documentation requirements for each escalation tier.

### Title 3: Optimization & Performance

**Section 3.1 — Metrics & Dashboards**
Key Performance Indicators (KPIs) to track logistics performance, technology system health, and compliance. Ground these in surgical logistics industry standards. At minimum:

*Operational KPIs:*
- Submission processing time (intake to completion) by request type
- On-time delivery rate for shipped trays
- Case coverage rate (percentage of scheduled surgeries fully equipped)
- Tray availability response time
- Urgent request response time vs. SLA target
- Request volume by type, by rep, by time period

*Technology KPIs:*
- Phone system uptime and call success rate
- Mobile app adoption rate (submissions via app vs. phone)
- Notification delivery success rate (email, Google Chat, push)
- Mean time to resolve system incidents
- Test coverage percentage (target: mobile app from 0% toward 80%+)
- Deployment frequency and success rate

*Compliance KPIs:*
- HIPAA incident count (target: zero)
- Audit log completeness
- PHI exposure events
- Government contractor compliance checklist completion rate

**Section 3.2 — Bottleneck Remediation**
A dedicated, analytical section explicitly addressing the weaknesses and bottlenecks you identified in your Mandate 1 analysis. For each bottleneck, provide:
- The root cause
- The operational impact (quantified where possible)
- A strategic, practical solution with implementation steps
- A timeline classification (immediate fix, 30-day target, 90-day target, future roadmap)
- The KPI that will indicate the bottleneck has been resolved

**Section 3.3 — Technology Roadmap**
A prioritized roadmap for completing and hardening the technology systems:
- Phase 1: Deploy mobile app edge functions and notification system
- Phase 2: HIPAA hardening (BAA, certificate pinning, audit logging, code obfuscation)
- Phase 3: Test coverage campaign (unit, widget, integration tests for mobile app)
- Phase 4: CI/CD pipeline and automated deployment
- Phase 5: Monitoring and alerting (Sentry/Datadog integration)
- Phase 6: Epicor ERP integration planning
- Phase 7: Transition from phone system to mobile app as primary intake channel

**Section 3.4 — Scaling Playbook**
Guidance for evolving this playbook as Shukla Surgical Support grows:
- When to hire for each defined future role
- How to update SOPs as new systems come online
- Quarterly playbook review cadence
- How to incorporate lessons learned from operational incidents

---

## Formatting & Stylistic Constraints

- **Format:** Output strictly in highly organized Markdown. Use headers (H1–H4), bulleted lists, numbered lists, checklists, and tables where appropriate.
- **Scannability:** Use bulleted points and checklists for all actionable steps, SOPs, and metrics. Avoid impenetrable walls of text. Every SOP should be executable by following the steps in sequence.
- **Thematic Anchors:** Embed an insightful, relevant quote (draw from philosophy, classic literature, military strategy, or elite business strategy) at the very beginning of Title 1, Title 2, and Title 3 to elegantly anchor the core ethos of that section.
- **Tone:** Successfully bridge the gap between high-level academic elegance and ground-level, startup practicality. This is a startup — the prose should feel both sophisticated and urgent. No filler. Every sentence earns its place.
- **Tables:** Use Markdown tables for the RACI matrix, KPI definitions (including target values, measurement frequency, and data source), and the technology roadmap timeline.
- **Cross-References:** Where an SOP references an escalation protocol, or a KPI references an SOP, include explicit cross-references (e.g., "See Section 2.2 — Escalation Tier 2").
- **Appendices:** Include appendices for:
  - A. Complete tray type catalog (all 22 types)
  - B. Glossary of surgical logistics terminology (SPD, ASC, UDI, GUDID, IFU, FCOTS, BI, CI, DPM, consignment, loaner set, case cart, preference card, etc.)
  - C. System architecture diagrams (describe in text/ASCII what the phone system and mobile app architectures look like)
  - D. Escalation contact matrix template

---

## Execution

Generate the entire Mandate 1 analysis and the complete playbook now. Do not truncate, summarize, or defer any section. This is a comprehensive document. Fill every section with the depth and rigor it demands.
