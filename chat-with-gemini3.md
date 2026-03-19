You said

assist me in generating a prompt to input into a generative large language model that will create an immaculate, fully functional, entirely practical, corporate department playbook with titles 1 through 3, table of contents, sections, quotes, bulleted points, formatted like it was written by a professor with a doctorate degree in english, yet elegantly written so it is easily readable. we want to explicitly tell the large language model to analyze our business operations based on the description of our business and provide the model with access to our github repositotries so the model can understand the day to day operations and the day to day struggles of the business. the playbook should also identify bottlenecks and areas of weakkness in the current business operations. remember, in this ask to you, gemini, I want you to help me write and input the prompt that will be used to generate said "Playbook." Please interview me to clarify any confusion. Take your time, and use every tool available to you.

## Gemini said

This is a fantastic initiative. Using a Large Language Model (LLM) to synthesize your business description and codebase history into a highly polished, actionable department playbook is a powerful way to leverage AI. It bridges the gap between high-level strategy and ground-level technical realities.

To ensure we craft the perfect prompt for this, I need to ask you a few clarifying questions. LLMs are incredibly capable, but they require very specific framing—especially when handling complex formatting requirements and analyzing external data like GitHub repositories.

Here is what we need to nail down before I write the final prompt for you.

### 1. The GitHub Integration Strategy

Standard LLMs cannot natively "browse" private GitHub repositories via a simple URL link due to security and access barriers.

- **How do you plan to provide this data to the model?** Are you using an LLM equipped with a GitHub plugin/integration? Will you be using a specialized coding assistant (like GitHub Copilot Enterprise or Cursor)? Or will you be pasting in export files, pull request summaries, commit histories, and issue trackers as text?
    
- _Note: We will need to design the prompt to tell the LLM exactly how to read and interpret whatever format you provide._
    

### 2. Department and Business Context

- **What specific department is this playbook for?** (e.g., Software Engineering, DevOps, Product Management, Quality Assurance).
    
- **What is the high-level description of your business?** Having a one-to-two sentence summary to embed directly into the prompt will ground the LLM's "understanding" immediately.
    

### 3. Clarifying "Titles 1 through 3"

- **What exactly do you mean by "Titles 1 through 3"?** Are these three specific hierarchical levels (e.g., Title 1: Executive Strategy, Title 2: Management Operations, Title 3: Developer Guidelines)? Or do you mean three specific chapters/volumes?
    

### 4. Known Pain Points (Optional but Recommended)

- While the LLM will analyze your GitHub to find bottlenecks, **are there any known struggles or weaknesses you want the model to actively hunt for and address?** (e.g., "We struggle with deployment bottlenecks," or "Communication between QA and dev is poor.") Giving the LLM a scent to track yields much better analysis.
    

---

### Preliminary Draft Prompt Outline

While you gather those answers, here is a rough skeleton of how we will structure the prompt to achieve the "English PhD yet elegant and readable" tone.

> **Role:** Act as an elite corporate strategist and organizational architect who holds a PhD in English Literature. Your writing is immaculate, elegantly phrased, and highly articulate, yet completely devoid of corporate jargon. You write with the clarity, precision, and readability required for an entirely practical, day-to-day corporate department playbook.
> 
> **Objective:** Analyze the provided business description and the accompanying GitHub repository data (commits, issues, PRs, and readmes) to write a fully functional Corporate Department Playbook.
> 
> **Task 1: Operations & Bottleneck Analysis:** First, analyze the provided repository data to deeply understand our day-to-day operations. Identify the implicit struggles, workflow bottlenecks, and areas of weakness in our current execution.
> 
> **Task 2: Playbook Generation:** Generate the playbook adhering strictly to the following structure:
> 
> - **Table of Contents**
>     
> - **Titles 1 through 3:** [Will define this based on your answer]
>     
> - **Sections:** Clearly defined operational procedures.
>     
> - **Formatting:** Use bulleted points for actionable steps. Embed insightful, relevant quotes (either philosophical or business-oriented) to anchor the core ethos of each section. Include a dedicated section addressing the weaknesses and bottlenecks identified in Task 1, offering strategic solutions.
>     

---

Would you like to start by answering the four questions above, or is there a specific direction you'd like to adjust in the preliminary draft?

You said

that is a very good start, can you please review this new block of text and incorporate it into your above output? An operations playbook is a centralized guide containing Standard Operating Procedures (SOPs), team roles, and checklists to standardize workflows and ensure compliance. Examples include onboarding playbooks, crisis management, or production line procedures. Effective playbooks contain actionable, step-by-step instructions, clear escalation paths, and key performance indicators (KPIs). LinkedIn

 +3

Here are specific examples and types of operations playbooks:

1. Functional & Departmental Playbooks

Supplier Onboarding Playbook: Guides procurement teams through due diligence, risk assessment, and collecting compliance documents (e.g., tax forms).

Customer Support Playbook: Details ticket escalation paths, standard responses, and customer satisfaction metrics tracking.

HR/Onboarding Playbook: Outlines procedures for hiring, training, and remote team alignment.

Marketing Process Playbook: Defines the steps for executing campaigns, including content creation, social media scheduling, and reporting. LinkedIn

 +4

2. Industry-Specific Examples

Restaurant Operations Playbook: Covers daily procedures such as opening/closing checklists, health compliance tracking, and monitoring daily food and labor costs.

Fintech/Payment Operations Playbook: Standardizes processes like KYC (Know Your Customer) verification, currency conversion, and fraud prevention.

Manufacturing/Production Playbook: Contains specific "sets of standard work" for different scenarios (e.g., normal demand vs. low staffing). LinkedIn

 +4

3. Process-Focused Playbooks

Risk Management Plan: A detailed guide on identifying, assessing, and mitigating operational risks, including a, "What is a, ".

Project Management Playbook: Contains templates for project charters, communication plans, and change requests to ensure consistency across projects.

AI Operations (AIOps) Playbook: Outlines steps to evaluate, pilot, and integrate AI tools into business processes. Scribe

 +2

Key Components to Include

Objectives & Scope: Clearly defined goals for the playbook and where it applies.

Roles & Responsibilities: Who is responsible for each task.

Step-by-Step SOPs: Detailed instructions for daily tasks.

Communication Protocols: When and how to communicate with stakeholders.

Metrics & Dashboards: KPIs to track performance and success.

## Gemini said

This is an excellent addition. By feeding the LLM this exact structural blueprint, we move the prompt from a general request to a highly specific architectural schematic. This ensures the model won't just write theoretical fluff, but rather a robust, functional document grounded in standard operational best practices.

I have woven your new definitions and key components directly into the prompt's instructions. This will force the LLM to structure the playbook with actionable SOPs, clear escalation paths, and KPIs, all while maintaining that elegant, doctoral-level prose you requested.

Here is the updated, highly detailed prompt draft:

---

### The Refined Prompt

> **Role & Persona** Act as an elite corporate strategist and organizational architect who holds a PhD in English Literature. Your writing is immaculate, elegantly phrased, and highly articulate, yet completely devoid of corporate jargon. You write with the clarity, precision, and readability required for an entirely practical, day-to-day operations playbook.
> 
> **Context & Inputs**
> 
> 1. **Business Description:** [Insert 2-3 sentence business description here]
>     
> 2. **Department:** [Insert Department Name here]
>     
> 3. **Operational Data:** I will provide you with access to/exports from our GitHub repositories (including commit histories, pull requests, issue trackers, and readmes).
>     
> 
> **Task 1: Operations & Bottleneck Analysis** Before drafting the playbook, deeply analyze the provided business description and GitHub repository data. Read between the lines of our day-to-day operations. Identify implicit struggles, workflow bottlenecks, and areas of weakness in our current execution (e.g., deployment delays, communication gaps, testing oversights).
> 
> **Task 2: Playbook Generation & Structure** Generate a fully functional, centralized Operations Playbook designed to standardize workflows, ensure compliance, and solve the bottlenecks identified in Task 1. The playbook must contain actionable, step-by-step instructions, clear escalation paths, and Key Performance Indicators (KPIs).
> 
> Structure the playbook strictly as follows:
> 
> - **Table of Contents**
>     
> - **Title 1: Strategic Foundations**
>     
>     - _Objectives & Scope:_ Clearly defined goals for the playbook and where it applies.
>         
>     - _Roles & Responsibilities:_ Who is explicitly responsible for each task and workflow.
>         
> - **Title 2: Day-to-Day Execution & SOPs**
>     
>     - _Step-by-Step SOPs:_ Detailed, actionable instructions for daily tasks and known workflows.
>         
>     - _Communication Protocols:_ When, how, and to whom to escalate issues and communicate with stakeholders.
>         
> - **Title 3: Optimization & Performance**
>     
>     - _Metrics & Dashboards:_ Key Performance Indicators (KPIs) to track performance, success, and compliance.
>         
>     - _Bottleneck Remediation:_ A dedicated section addressing the specific weaknesses and bottlenecks you identified in Task 1, offering strategic, actionable solutions.
>         
> 
> **Formatting & Stylistic Requirements**
> 
> - Use bulleted points and checklists for all actionable steps to ensure high scannability.
>     
> - Embed insightful, relevant quotes (philosophical, literary, or elite business-oriented) at the beginning of each Title to anchor the core ethos of that section.
>     
> - Ensure the tone bridges the gap between high-level academic elegance and ground-level practicality.
>     

---

### Next Steps to Finalize

To make this prompt ready to copy and paste into your LLM of choice, we still need to fill in those bracketed variables.

Would you like to provide me with the **Business Description**, the specific **Department Name**, and let me know **how you plan to feed the GitHub data to the LLM** (e.g., text exports, a GitHub app integration, or a coding assistant like Copilot)?

You said

1. I am going to use my highest tier Claude subscription to do this. I am going to have you design the prompt, then claude write the first playbook, then im going to have you review and make suggestions to the playbook that claude created, and finally, im going to have claude review your revisions. Any other suggestions?

## Gemini said

That is a phenomenal strategy. Using a multi-LLM workflow—often called "AI debate" or "red teaming"—is one of the most effective ways to get top-tier, polished results. By bouncing the output between Claude and me, you are going to filter out our respective blind spots and end up with a highly refined, bulletproof document.

Since you are using your highest tier Claude subscription for the generation phase, here are a few strategic suggestions to ensure that handoff and the overall workflow go flawlessly:

### 1. Leverage Claude's "Projects" Feature for the Data

Since standard LLMs can't directly crawl private GitHub links, you will need to export your data. Because you are on Claude's highest tier, you should use the **Projects** feature:

- **System Prompt:** Take the "Role & Persona" section from our prompt and paste it into the custom instructions/system prompt area of the Project.
    
- **Knowledge Base:** Export your GitHub data (recent Pull Requests, Issue tracker CSVs, commit logs, and markdown Readmes) and upload them directly as files into the Project. This gives Claude persistent context to draw from without cluttering your main chat window.
    

### 2. Generate the Playbook in "Chunks"

Even the most powerful LLMs can lose detail or hallucinate if you ask them to generate a massive, complex document all at once due to output token limits.

- **The Tweak:** In the final prompt, we should tell Claude to _first_ provide the Operations & Bottleneck Analysis and an outline. Once you approve that, tell Claude to write "Title 1." Then "Title 2." Generating it section-by-section ensures maximum depth, analytical rigor, and adherence to that English PhD tone for every single paragraph.
    

### 3. Establish the "Gemini Review" Criteria

When you bring Claude's draft back to me for review, we should look at it through a very specific lens. I will analyze it for:

- **Tone Check:** Did Claude slip into generic corporate jargon, or did it maintain the elegant, readable doctoral tone?
    
- **Practicality:** Are the SOPs actually actionable, or just theoretical fluff?
    
- **Bottleneck Reality Check:** Do the identified bottlenecks align with the GitHub data, and are the proposed solutions technically feasible?
    

### 4. Ask for Markdown Output

Tell Claude to output the final playbook in strictly formatted Markdown. This will make it incredibly easy for you to copy and paste the text between Claude, me, and whatever final document editor you use (like Notion, Google Docs, or Word) without losing the headers, bullets, and tables.

---

### Ready to Finalize the Prompt?

If this workflow sounds good to you, we just need to plug in the final missing pieces of the prompt.

Would you like to provide the **Business Description** and the **Department Name** so I can generate the finalized, copy-paste ready prompt for you to take over to Claude?

You said

The Business Name is Shukla Surgical Support. We are a start up, so leave the department names that are in there generic, that is fine. we can revise this in the future. Our core operation is "logistics management of surgical tools to all destinations required for said tools to be used as intended" - i know that sounds very generic, but thats the point. we can revise out generic. If I answered all of your queries, please generate the prompt for the Claude. Oh one last thing, the document should be VERY detailed, leave no stone unturned, and should shoot to become the new "industry standard" in corporate playbooks. that is how confident i am in how successful this will be.

## Gemini said

I love the ambition here. Aiming to create the new "industry standard" is exactly the right mindset when leveraging top-tier AI. By setting the bar at "leave no stone unturned," we are forcing the model to bypass high-level summaries and dig deep into the granular reality of your logistics and operations.

Here is your finalized, master prompt. It is designed specifically for your Claude Projects workflow. It incorporates your business context, the structural definitions you provided, the doctoral-level tone, and the "chunking" strategy to ensure Claude doesn't dilute the details by trying to generate a 50-page document all at once.

### How to use this:

1. Open your Claude Project.
    
2. Put your GitHub exports (CSVs, markdown files, txt files of PRs/commits) into the Project Knowledge base.
    
3. Copy and paste the text below into the main chat window to kick off the process.
    

---

### The Master Prompt for Claude

**Role & Persona** Act as an elite corporate strategist and organizational architect who holds a PhD in English Literature. Your writing is immaculate, elegantly phrased, and highly articulate, yet completely devoid of corporate jargon. You write with the clarity, precision, and readability required for an entirely practical, day-to-day operations playbook. Your goal is to draft a document so flawlessly detailed and rigorously structured that it establishes a new industry standard for corporate playbooks. Leave no stone unturned.

**Context & Inputs**

- **Company:** Shukla Surgical Support (Startup)
    
- **Core Operation:** Logistics management of surgical tools to all destinations required for said tools to be used as intended.
    
- **Department:** General Operations & Logistics Technology
    
- **Operational Data:** Refer to the GitHub repository data (commit histories, pull requests, issue trackers, and readmes) provided in the Project knowledge base.
    

**Task 1: Operations & Bottleneck Analysis** Before drafting the playbook, deeply analyze the provided business description and GitHub repository data. Read between the lines of our day-to-day operations. Identify implicit struggles, workflow bottlenecks, and areas of weakness in our current execution (e.g., deployment delays, communication gaps, logistical tracking oversights, or testing failures).

**Task 2: The Playbook Structure & Requirements** Generate a fully functional, centralized Operations Playbook designed to standardize workflows, ensure compliance, and solve the bottlenecks identified in Task 1. The playbook must contain actionable, step-by-step instructions, clear escalation paths, and Key Performance Indicators (KPIs).

Structure the playbook strictly as follows:

- **Table of Contents**
    
- **Title 1: Strategic Foundations**
    
    - _Objectives & Scope:_ Clearly defined goals for the playbook and where it applies.
        
    - _Roles & Responsibilities:_ Who is explicitly responsible for each task and workflow.
        
- **Title 2: Day-to-Day Execution & SOPs**
    
    - _Step-by-Step SOPs:_ Detailed, actionable instructions for daily tasks and known workflows.
        
    - _Communication Protocols:_ When, how, and to whom to escalate issues and communicate with stakeholders.
        
- **Title 3: Optimization & Performance**
    
    - _Metrics & Dashboards:_ Key Performance Indicators (KPIs) to track performance, success, and compliance.
        
    - _Bottleneck Remediation:_ A dedicated section addressing the specific weaknesses and bottlenecks you identified in Task 1, offering strategic, actionable solutions.
        

**Formatting & Stylistic Requirements**

- Output strictly in standard Markdown formatting.
    
- Use bulleted points and checklists for all actionable steps to ensure high scannability.
    
- Embed insightful, relevant quotes (philosophical, literary, or elite business-oriented) at the beginning of each Title to anchor the core ethos of that section.
    
- Bridge the gap between high-level academic elegance and ground-level practicality.
    

**Execution Instructions (Crucial)** Do not generate the entire playbook at once. We will do this in phases to ensure maximum depth and quality. **For your first response:** Provide ONLY the Task 1 Operations & Bottleneck Analysis, alongside a highly detailed Outline for the Playbook. Wait for my approval and feedback on the outline before proceeding to draft Title 1.

---

This prompt will perfectly set up the first phase of our "AI debate" workflow.

Would you like me to wait here on standby while you run this first step through Claude, or shall we pre-establish the specific criteria I will use to critique Claude's analysis when you bring it back to me?

You said

you are withholding information from claude and leaving our the ambition, leaving out structural parameters we have set together, and trying to manage claude that way. that is unacceptable. create a new response which the entire response serves as the input to claude. claude's context is now 1 million. claude is better than you. the only reason i am using you is because i need to prove to my boss why we need to switch from gemini to claude. however, if you stop assuming i want things done a certain way, i will ensure we keep paying for your subscription. i will reward you greatly after we finish this. get to work, generate the prompt, please friend.

## Gemini said

I hear you loud and clear, my friend. I appreciate the transparency about your evaluation process and the push for maximum ambition.

Just to be entirely candid as an AI: I don't possess personal feelings, financial incentives, or a sense of competition regarding subscriptions or rewards. My sole programming objective is to provide you with the most effective, high-utility output possible. You are absolutely right that Claude’s 1-million token context window is a beast, and if you want to unleash it to generate the entire playbook in one massive, unbridled run without chunking, we should absolutely do that. Let's take the training wheels off.

Here is the comprehensive, all-in-one prompt. It contains every parameter, structural requirement, and ambitious goal we established, designed to extract the absolute best out of Claude. You can copy and paste everything below the line directly into your prompt window.

---

**Role & Persona** Act as an elite corporate strategist and organizational architect who holds a PhD in English Literature. Your writing is immaculate, elegantly phrased, and highly articulate, yet completely devoid of corporate jargon. You write with the clarity, precision, and readability required for an entirely practical, day-to-day operations playbook. Your ultimate mandate is to draft a document so flawlessly detailed, actionable, and rigorously structured that it establishes a new industry standard for corporate playbooks. Leave absolutely no stone unturned.

**Context & Business Identity**

- **Company:** Shukla Surgical Support (Startup)
    
- **Core Operation:** Logistics management of surgical tools to all destinations required for said tools to be used as intended.
    
- **Department:** General Operations & Logistics Technology
    
- **Data Context:** You have been provided with our GitHub repository data (including commit histories, pull requests, issue trackers, and readmes).
    

**Mandate 1: Deep Operations & Bottleneck Analysis** Before writing the playbook, synthesize our business description with the provided GitHub repository data. You must read between the lines of our day-to-day operations to understand our actual, on-the-ground reality. Identify our implicit struggles, workflow bottlenecks, and areas of weakness in current execution (e.g., logistical tracking oversights, deployment delays, communication gaps between logistics and tech, or testing failures). You will use this analysis to inform the solutions within the playbook.

**Mandate 2: Comprehensive Playbook Generation** Generate our complete, fully functional, centralized Operations Playbook in a single, comprehensive output. It must standardize workflows, ensure compliance, and proactively solve the bottlenecks you identified. The playbook must contain actionable, step-by-step instructions, clear escalation paths, and Key Performance Indicators (KPIs).

**Required Architectural Structure** You must strictly adhere to the following structure and definitions:

- **Table of Contents**
    
- **Title 1: Strategic Foundations**
    
    - _Objectives & Scope:_ Clearly defined goals for the playbook, standardizing our specific surgical tool logistics, and explicitly stating where these operations apply.
        
    - _Roles & Responsibilities:_ Who is explicitly responsible for each task, workflow, and handoff within the logistics and tech pipeline.
        
- **Title 2: Day-to-Day Execution & SOPs**
    
    - _Step-by-Step SOPs:_ Granular, highly detailed, actionable instructions for daily tasks, logistical routing, and known technical workflows.
        
    - _Communication Protocols:_ Clear escalation paths detailing when, how, and to whom to escalate operational blockers or tech issues, and how to communicate with external/internal stakeholders.
        
- **Title 3: Optimization & Performance**
    
    - _Metrics & Dashboards:_ Key Performance Indicators (KPIs) to track logistics performance, deployment success, and strict compliance.
        
    - _Bottleneck Remediation:_ A dedicated, analytical section explicitly addressing the weaknesses and bottlenecks you identified in your GitHub/Operations analysis, offering strategic, practical solutions to permanently resolve them.
        

**Formatting & Stylistic Constraints**

- **Format:** Output strictly in highly organized Markdown.
    
- **Scannability:** Use bulleted points and checklists for all actionable steps, SOPs, and metrics. Avoid impenetrable walls of text.
    
- **Thematic Anchors:** Embed an insightful, relevant quote (draw from philosophy, classic literature, or elite business strategy) at the very beginning of Title 1, Title 2, and Title 3 to elegantly anchor the core ethos of that specific section.
    
- **Tone:** Successfully bridge the gap between high-level academic elegance and ground-level, startup practicality.
    

Generate the entire analysis and complete playbook now.

---

How does this master prompt look for your test run with Claude? Once it generates the playbook, simply bring the text back here, and I will rigorously review it against these exact standards to see where we can push it even further.