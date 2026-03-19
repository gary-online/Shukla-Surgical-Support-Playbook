# Operations Playbook — Interview Questions

> These questions map 1:1 to the playbook structure. Every answer will directly replace the assumptions currently in the document. Answer in whatever depth feels right — the more detail, the fewer follow-up rounds we'll need.

---

## Context Reset

The original draft assumed a small logistics startup. The reality is a South Florida factory operation with ~$200M in assets, zero debt, and technology systems (phone agent, mobile app) that are one piece of a much larger business. Every question below is asked with that correction in mind.

---

## Mandate 1: Deep Operations & Bottleneck Analysis

### Company Identity & Scale

1. Describe Shukla Surgical Support as you would to someone who knows nothing about it. What does the company actually *make* or *do* at the factory level?
2. What is manufactured or assembled at the South Florida facility? Are the 22 tray types manufactured in-house, assembled from sourced components, or something else entirely?
3. How many employees does the company have? Rough breakdown by function (factory floor, sales, admin/ops, management, IT)?
4. What does the $200M in assets primarily consist of — manufacturing equipment, inventory, real estate, IP, contracts?
5. Who are your customers? Hospitals directly? Distributors? GPOs? Government agencies (VA, DoD)?
6. What does your government contractor status actually entail? What contracts, and with whom?
7. How many surgical cases do your products support per month/year, roughly?

### Factory & Manufacturing Operations

8. Walk me through what happens on the factory floor from raw materials to a finished, packaged tray ready to ship.
9. What manufacturing standards or certifications does the factory hold? (ISO 13485, FDA 21 CFR 820 QMS, GMP, etc.)
10. Does the factory handle sterilization in-house, or do trays ship non-sterile for hospital SPD processing?
11. What quality control steps exist in the manufacturing process?
12. What equipment is on the factory floor? Any specialized machinery that is critical to operations?
13. How is production scheduled? Made-to-order, made-to-stock, or a mix?
14. What is the production capacity vs. current utilization?
15. Are there any raw material or component sourcing challenges? Single-source dependencies?

### Organizational Structure

16. What is the actual org chart? Who reports to whom?
17. What is your role day to day beyond CITO? Do you have operational, strategic, or management responsibilities beyond technology?
18. Who makes decisions about production scheduling, inventory allocation, shipping priorities?
19. Is there a CEO, COO, CFO, or other C-suite? What do they handle?
20. Is "Shukla" a family name — is this a family-owned business? Does that affect decision-making or structure?

### Current Day-to-Day Operations (Without Technology Systems)

21. Before the phone agent and mobile app existed, how did the company operate? What did the workflow look like?
22. What percentage of daily operations does the phone agent/mobile app actually touch? What are the other 80% (or 50%, or 95%) of operations that the current playbook draft completely ignores?
23. Walk me through a typical day at the company from open to close — not just the tech-mediated parts, but everything.
24. What systems are already in place that the playbook draft doesn't mention? (ERP, MES, WMS, accounting software, CRM, quality management systems, etc.)
25. How does order management work today? How does a customer order come in, get processed, and get fulfilled?
26. How does inventory management actually work right now — not just the 22 tray types for field reps, but all inventory (raw materials, WIP, finished goods, consignment)?
27. What shipping and logistics infrastructure exists beyond FedEx labels for reps? Do you have a shipping department? Loading docks? Carrier contracts?

### The Phone Agent & Mobile App — Actual Role

28. What specific problem were the phone agent and mobile app built to solve? What was the pain point that triggered building them?
29. In the context of the full business operation, how important are these systems on a scale of 1-10?
30. Who actually uses the phone agent today? How many calls per day, and what are the most common reasons for calling?
31. What is the mobile app supposed to replace or improve, specifically?
32. Are there other technology projects that are more critical to the business than these two systems?

### Actual Bottlenecks & Pain Points

33. What are the top 3-5 things that actually go wrong in your operations? Not theoretical risks — things that have happened and caused real problems.
34. Where do you lose money? What processes are inefficient?
35. What do your customers complain about?
36. What keeps you or the leadership team up at night?
37. Are there any regulatory or compliance issues that are active concerns right now?
38. What is the biggest operational risk the company actually faces?

---

## Title 1: Strategic Foundations

### Section 1.1 — Objectives & Scope

39. What should this playbook actually govern? The full factory operation? Just the logistics/field operations? Just the technology-mediated workflows? Everything?
40. Are there other playbooks, SOPs, or operational manuals that already exist for other parts of the business (e.g., manufacturing SOPs, quality manuals, safety procedures)?
41. If those exist, how does this playbook relate to them — does it supplement, replace, or sit alongside them?
42. Who is the actual intended audience for this playbook? Factory floor workers? Field sales reps? Office admins? Management? All of the above?
43. What outcomes would make you say "this playbook was worth the effort"?

### Section 1.2 — Roles & Responsibilities

44. List every distinct role/position that exists at the company today (not future roles — actual current employees and what they do).
45. For the six request types handled by the phone agent/mobile app — who actually processes them today? Is it you? An admin? Multiple people?
46. Who handles shipping and logistics — is there a dedicated shipping team or department?
47. Who handles billing and invoicing? Is billing for surgical cases separate from other billing?
48. Who interacts with customers/hospitals directly besides sales reps?
49. Who handles quality, compliance, and regulatory matters?
50. Who handles procurement and purchasing?
51. Are there roles or responsibilities that are currently falling through the cracks because no one owns them?

### Section 1.3 — Regulatory & Compliance Framework

52. What FDA registrations and clearances does the company hold? Are the trays Class I, Class II, or Class III devices?
53. Is the facility FDA-registered and inspected? When was the last FDA inspection, and what was the outcome?
54. What quality management system is in place? ISO 13485 certified?
55. Are you actually subject to HIPAA, or was that an assumption? Do you handle any patient data at all, in any system?
56. What specific government contractor compliance obligations are you currently under? (FAR clauses, DFARS, CMMC, etc.)
57. Do you have a UDI strategy already in place, or is that a gap? Are trays registered in GUDID?
58. What sterilization validation documentation do you provide with trays? IFUs?
59. Are there any active regulatory concerns, warning letters, 483 observations, or corrective actions?
60. What insurance and liability requirements affect operations? Product liability coverage?
61. Do you have existing compliance staff or use outside consultants for regulatory matters?

---

## Title 2: Day-to-Day Execution & SOPs

### Section 2.1 — Standard Operating Procedures

#### General SOP Questions

62. What SOPs already exist in written form at the company? (Manufacturing, quality, safety, shipping, etc.)
63. What processes are currently undocumented but should be?
64. How are SOPs currently maintained and updated? Is there a document control process?

#### Request Type SOPs (Phone Agent / Mobile App)

65. For each of the six request types — walk me through exactly what happens today from the moment the request comes in to when it's considered done:
    - **PPS Case Report:** What information do you actually need? What do you do with it? Where does the billing record go?
    - **FedEx Label Request:** Who generates the label? What system? Who packs and ships? From where?
    - **Bill Only Request:** How does this differ from a PPS Case Report in practice? What triggers it?
    - **Tray Availability:** How do you actually determine if a tray is available? Where do you look? How do you decide?
    - **Delivery Status:** Where do you check? How do you communicate back?
    - **Other:** What actually comes in under "Other"? Give me examples of real requests.
66. What is the actual volume of each request type per day/week?
67. Are there request types missing from this list that should exist?

#### Factory & Production SOPs

68. What are the critical daily production operations that need SOPs in this playbook (if this playbook covers factory operations)?
69. What does the daily startup look like for the factory? Opening procedures, equipment checks, etc.?
70. What does end-of-day look like?
71. What is the receiving process for raw materials/components?
72. What is the finished goods inspection and release process?
73. How does packaging and labeling work?
74. What is the shipping/dispatch process for outbound orders (not just FedEx labels for reps)?

#### Inventory & Warehouse SOPs

75. What inventory systems are in place? Software? Physical processes?
76. How is inventory counted and reconciled? How often?
77. How is consignment inventory tracked — both what's out in the field and what's at the factory?
78. What is the process when a tray comes back from the field? Inspection? Refurbishment? Re-sterilization coordination?

### Section 2.2 — Communication Protocols

79. What communication channels does the company actually use? (Phone, email, Slack, Teams, Google Chat, text, radio, etc.)
80. When something goes wrong operationally, what actually happens? Who calls whom? Is there a chain of command?
81. What are the actual emergencies that have occurred? Walk me through 2-3 real incidents and how they were handled.
82. Is there an after-hours protocol? Who is on call? For what?
83. How do you communicate with hospitals/facilities when there's a problem with an order or delivery?
84. How do sales reps communicate with the factory/office day to day (outside of the phone agent)?
85. Are there regular meetings — daily standups, weekly ops reviews, etc.?

---

## Title 3: Optimization & Performance

### Section 3.1 — Metrics & Dashboards

86. What metrics does the company currently track? What reports exist?
87. What KPIs does leadership actually look at? What do they care about?
88. Are there metrics that you wish you tracked but don't?
89. What does "good performance" look like for this company? How would you define it?
90. Is there a dashboard or reporting tool in use today? (Power BI, Looker, spreadsheets, ERP reports, etc.)
91. What are the financial metrics that matter? (Margins, cost per unit, revenue per rep, etc. — only what you're comfortable sharing for playbook context.)

### Section 3.2 — Bottleneck Remediation

92. Now that we've discussed real operations — what are the bottlenecks you actually want this playbook to address?
93. For each bottleneck: what's the root cause, what's the impact, and do you have a solution in mind or do you want recommendations?
94. Are there bottlenecks in manufacturing/production that should be addressed?
95. Are there bottlenecks in the sales-to-fulfillment pipeline?
96. Are there bottlenecks in the technology systems (phone agent, app, or other systems)?
97. Are there people/process bottlenecks — things that depend on one person or one manual step?

### Section 3.3 — Technology Roadmap

98. Beyond the phone agent and mobile app, what is the full technology landscape at the company? List every system. (ERP, MES, QMS, CRM, accounting, email, file storage, etc.)
99. What technology investments are planned or under consideration?
100. Is Epicor ERP actually in the picture, or was that speculative? If yes, what's the timeline and scope?
101. What is the actual priority order for technology projects right now?
102. What is the IT budget and staffing situation? Just you, or is there a team?
103. Are there technology pain points outside of the phone agent and app that are more urgent?

### Section 3.4 — Scaling Playbook

104. What does growth look like for this company? Are you planning to grow revenue, headcount, product lines, geographies?
105. What are the growth constraints? What would break first if volume doubled?
106. Are there hiring plans? For what roles?
107. What does the 1-year, 3-year, and 5-year vision look like?
108. How does this playbook need to evolve as the company grows? What should it anticipate?

---

## Appendices

### Appendix A — Tray Type Catalog

109. For each of the 22 tray types — can you provide: full product name, description/intended use, key instruments included, sterilization method, and any special handling requirements?
110. Are there tray types that are more critical or higher-volume than others?
111. Are there new tray types in development?
112. Are there tray types being discontinued?

### Appendix B — Glossary

113. Are there company-specific terms, acronyms, or jargon that the playbook should define beyond standard surgical logistics terminology?
114. Are there terms in the current glossary that are irrelevant to your actual operations?

### Appendix C — System Architecture

115. Should the system architecture appendix cover only the phone agent and mobile app, or should it include all technology systems?
116. Is there a network/infrastructure diagram for the facility?

### Appendix D — Escalation Contact Matrix

117. Who are the actual people that belong on the escalation matrix today? (Names/roles, not necessarily phone numbers for this document.)
118. Are there external contacts that should be on this matrix? (Key customers, vendors, regulatory contacts, legal counsel, insurance?)

---

## Final Questions

119. Is there anything about the company, its operations, or its challenges that I haven't asked about but should have?
120. What is the single most important thing this playbook needs to get right?
121. Are there any sections in the current draft format that you'd want to add, remove, or restructure?
122. What is the timeline for getting this playbook finalized?
123. Who else should review or contribute to this playbook before it's ratified?
