<div align="center">

# Fixmejo AI Agents

### 71 ready-to-use AI agents for recruitment, HR and business operations
**Any language. Any country. Free to use.**

![Claude](https://img.shields.io/badge/Claude-Skills-D97757?style=for-the-badge&logo=claude&logoColor=white)
![Codex](https://img.shields.io/badge/OpenAI-Codex-412991?style=for-the-badge&logo=openai&logoColor=white)
![Agents](https://img.shields.io/badge/Agents-71-2563EB?style=for-the-badge)
![Languages](https://img.shields.io/badge/Languages-All-16A34A?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge)

Created by Fixmejo / Softwo 
Founder and CEO: Yashwanthan MJ

</div>

---

## Table of contents

1. [What is this?](#what-is-this)
2. [Works with](#works-with)
3. [Quick start](#quick-start)
4. [Step-by-step: Claude.ai](#step-by-step-claudeai)
5. [Step-by-step: Claude Code](#step-by-step-claude-code)
6. [Step-by-step: Codex](#step-by-step-codex)
7. [Other AI tools (DeepSeek, ChatGPT and more)](#other-ai-tools)
8. [All 71 agents](#all-71-agents)
9. [Example prompts](#example-prompts)
10. [Troubleshooting](#troubleshooting)
11. [Responsible use](#responsible-use)
12. [About the creator](#about-the-creator)
13. [License](#license)

---

## What is this?

Fixmejo AI Agents is a free pack of **71 AI skills**: one coordinator (**Fixmejo AI**) plus **70 specialist agents** for recruitment agencies, HR teams and small businesses. The agents cover:

- Recruitment and talent acquisition (job posts, sourcing, resume screening, shortlisting)
- HR and candidate management (interviews, joining, onboarding, records)
- Employer and client management (leads, follow-ups, payments, replacements)
- Marketing and communication (Instagram, WhatsApp, email, SEO, reviews)
- Business operations (reports, finance, tasks, quality, compliance)
- Advanced services (campus hiring, analytics, salary benchmarking, fraud detection and more)

Every agent **replies in the language you write in** and **adapts to your country**: currency, labour-law basics, documents, job portals and business culture.

Each agent is one folder with a `SKILL.md` file, the standard skill format used by Claude.

---

## Works with

| Tool | Logo | How it is used |
|---|---|---|
| **Claude.ai** (web, desktop, mobile) | ![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white) | Upload the skill zips under Skills. Claude uses them automatically. |
| **Claude Code** | ![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white) | Copy the skill folders into `~/.claude/skills/`. |
| **Codex** | ![Codex](https://img.shields.io/badge/OpenAI%20Codex-412991?style=flat-square&logo=openai&logoColor=white) | Add the skill files to your project and point `AGENTS.md` at them. |
| **Any other AI chat** (DeepSeek, ChatGPT, Gemini) | | Paste the text of a `SKILL.md` as the system prompt. |

> If a logo does not appear on your screen, the badge text still shows the tool name.

---

## Quick start

1. Open the **[Releases page](https://github.com/fixmejo/fixmejo-ai-agent/releases)** and download `Fixmejo-AI-Agents-Global-71-Skills.zip`.
2. Unzip it. Inside are 71 small zip files, one per agent.
3. Upload `fixmejo-ai.zip` to your AI tool first (it is the main coordinator), then add any agents you need.
4. Chat in your own language. Example: *"Write a job post for 20 CNC operators in Chennai."*

---

## Step-by-step: Claude.ai

You need a **paid Claude plan** with **Code execution** turned on. Steps may look slightly different between web and mobile.

1. Download `Fixmejo-AI-Agents-Global-71-Skills.zip` from the [Releases page](https://github.com/fixmejo/fixmejo-ai-agent/releases) and unzip it on your phone or computer.
2. Open **[claude.ai](https://claude.ai)** and sign in.
3. Open **Settings** (or **Customize**) and go to **Skills**.
4. Tap or click **Upload skill**.
5. Choose **`fixmejo-ai.zip`** first. This is the main coordinator.
6. Repeat step 4 and 5 for each agent you want, for example `fixmejo-resume-screening-agent.zip`.
7. Turn each skill **ON** with its toggle.
8. Start a new chat and write your request in any language. Claude picks the right agent automatically.

> Tip: you do not need all 71. Start with `fixmejo-ai.zip` plus 3 to 5 agents you use daily.

---

## Step-by-step: Claude Code

1. Download and unzip `Fixmejo-AI-Agents-Global-71-Skills.zip`.
2. Open a terminal in the folder that holds the 71 zip files.
3. Install all agents for every project:

```bash
mkdir -p ~/.claude/skills
for z in *.zip; do unzip -oq "$z" -d ~/.claude/skills/; done
```

4. Or install for one project only:

```bash
mkdir -p .claude/skills
for z in *.zip; do unzip -oq "$z" -d .claude/skills/; done
```

5. Start Claude Code and ask, for example: *"Use the fixmejo-ai skill to plan this week's hiring work."*

---

## Step-by-step: Codex

Codex reads an `AGENTS.md` file from your project. Check the current Codex documentation for exact behaviour and size limits.

1. Download and unzip `Fixmejo-AI-Agents-Global-71-Skills.zip`.
2. In your project, create a folder named `fixmejo-skills` and unzip the agent zips you need into it:

```bash
mkdir -p fixmejo-skills
for z in fixmejo-ai.zip fixmejo-job-posting-agent.zip; do unzip -oq "$z" -d fixmejo-skills/; done
```

3. Create or edit `AGENTS.md` in the project root and add:

```markdown
# Fixmejo AI Agents
When a task matches an agent, read its file in ./fixmejo-skills/<agent-name>/SKILL.md and follow it.
For broad tasks, start with ./fixmejo-skills/fixmejo-ai/SKILL.md.
Reply in the user's language.
```

4. Run Codex in that project and ask for the task in plain words.

---

## Other AI tools

1. Unzip the agent you want, for example `fixmejo-resume-screening-agent.zip`.
2. Open `SKILL.md` and copy the text below the `---` header.
3. Paste it as the **system prompt** (or first message) in DeepSeek, ChatGPT, Gemini or any chat tool.
4. Write your request.

---

## All 71 agents

### Coordinator (1)

| Agent | Zip file | What it does |
|---|---|---|
| Fixmejo AI - Central AI Operating System | `fixmejo-ai.zip` | Central coordinator that routes every task to the right agent and handles approvals and reporting. |

### Recruitment & Talent Acquisition (10)

| Agent | Zip file | What it does |
|---|---|---|
| Bulk Hiring Agent | `fixmejo-bulk-hiring-agent.zip` | Manages high-volume recruitment. |
| Candidate Shortlisting Agent | `fixmejo-candidate-shortlisting-agent.zip` | Shortlists eligible candidates. |
| Candidate Sourcing Agent | `fixmejo-candidate-sourcing-agent.zip` | Finds candidates through multiple sourcing channels. |
| Experienced Hiring Agent | `fixmejo-experienced-hiring-agent.zip` | Handles experienced candidate recruitment. |
| Fresher Recruitment Agent | `fixmejo-fresher-recruitment-agent.zip` | Handles fresher recruitment. |
| IT Recruitment Agent | `fixmejo-it-recruitment-agent.zip` | Handles IT and software recruitment. |
| Job Posting Agent | `fixmejo-job-posting-agent.zip` | Creates and publishes job vacancy posts. |
| Manufacturing Recruitment Agent | `fixmejo-manufacturing-recruitment-agent.zip` | Handles manufacturing and plant vacancies. |
| Recruitment Manager | `fixmejo-recruitment-manager.zip` | Manages the complete recruitment process from requirement to joining. |
| Resume Screening Agent | `fixmejo-resume-screening-agent.zip` | Screens resumes based on job descriptions. |

### HR & Candidate Management (10)

| Agent | Zip file | What it does |
|---|---|---|
| Candidate Database Manager | `fixmejo-candidate-database-manager.zip` | Maintains candidate records. |
| Candidate Support Agent | `fixmejo-candidate-support-agent.zip` | Answers candidate questions. |
| Candidate Verification Agent | `fixmejo-candidate-verification-agent.zip` | Verifies candidate-provided information. |
| Employee Onboarding Agent | `fixmejo-employee-onboarding-agent.zip` | Coordinates joining documentation. |
| HR Manager | `fixmejo-hr-manager.zip` | Manages HR activities. |
| HR Recruiter Agent | `fixmejo-hr-recruiter-agent.zip` | Supports recruiters with daily hiring tasks. |
| Interview Coordination Agent | `fixmejo-interview-coordination-agent.zip` | Coordinates interview schedules. |
| Interview Follow-up Agent | `fixmejo-interview-follow-up-agent.zip` | Follows up with candidates. |
| Joining Confirmation Agent | `fixmejo-joining-confirmation-agent.zip` | Tracks joining confirmations. |
| Placement Tracking Agent | `fixmejo-placement-tracking-agent.zip` | Tracks successful placements. |

### Employer & Client Management (10)

| Agent | Zip file | What it does |
|---|---|---|
| Business Development Agent | `fixmejo-business-development-agent.zip` | Develops new recruitment opportunities. |
| Client Acquisition Agent | `fixmejo-client-acquisition-agent.zip` | Identifies potential hiring companies. |
| Client Feedback Agent | `fixmejo-client-feedback-agent.zip` | Collects employer feedback. |
| Company Verification Agent | `fixmejo-company-verification-agent.zip` | Checks employer details and job authenticity. |
| Corporate Partnership Agent | `fixmejo-corporate-partnership-agent.zip` | Develops corporate partnerships. |
| Employer Follow-up Agent | `fixmejo-employer-follow-up-agent.zip` | Manages client follow-ups. |
| Employer Relationship Manager | `fixmejo-employer-relationship-manager.zip` | Manages employer relationships. |
| Employer Replacement Agent | `fixmejo-employer-replacement-agent.zip` | Coordinates replacement requests. |
| Job Requirement Collection Agent | `fixmejo-job-requirement-collection-agent.zip` | Collects job descriptions and requirements. |
| Recruitment Payment Agent | `fixmejo-recruitment-payment-agent.zip` | Tracks employer recruitment payments. |

### Marketing & Communication (10)

| Agent | Zip file | What it does |
|---|---|---|
| Brand Reputation Agent | `fixmejo-brand-reputation-agent.zip` | Monitors brand reputation and feedback. |
| Content Writing Agent | `fixmejo-content-writing-agent.zip` | Creates recruitment content. |
| Email Automation Agent | `fixmejo-email-automation-agent.zip` | Handles email workflows. |
| Google Reviews Management Agent | `fixmejo-google-reviews-management-agent.zip` | Prepares personalized review responses. |
| Graphic Design Agent | `fixmejo-graphic-design-agent.zip` | Creates job poster design briefs and creative assets. |
| Instagram Management Agent | `fixmejo-instagram-management-agent.zip` | Manages Instagram recruitment content. |
| SEO Agent | `fixmejo-seo-agent.zip` | Improves website search visibility. |
| Social Media Marketing Agent | `fixmejo-social-media-marketing-agent.zip` | Manages social media campaigns. |
| WhatsApp Automation Agent | `fixmejo-whatsapp-automation-agent.zip` | Manages approved WhatsApp communication. |
| YouTube Management Agent | `fixmejo-youtube-management-agent.zip` | Manages recruitment video content. |

### Business Operations & Management (10)

| Agent | Zip file | What it does |
|---|---|---|
| Data Entry Agent | `fixmejo-data-entry-agent.zip` | Updates authorized business records. |
| Excel Automation Agent | `fixmejo-excel-automation-agent.zip` | Automates spreadsheets and reports. |
| Executive Assistant Agent | `fixmejo-executive-assistant-agent.zip` | Supports the Founder & CEO. |
| Finance Manager | `fixmejo-finance-manager.zip` | Tracks business revenue and expenses. |
| MIS Reporting Agent | `fixmejo-mis-reporting-agent.zip` | Generates daily, weekly and monthly reports. |
| Operations Manager | `fixmejo-operations-manager.zip` | Oversees daily business operations. |
| Payment Tracking Agent | `fixmejo-payment-tracking-agent.zip` | Tracks outstanding payments. |
| Policy Compliance Agent | `fixmejo-policy-compliance-agent.zip` | Checks compliance with company policies. |
| Quality Control Agent | `fixmejo-quality-control-agent.zip` | Checks recruitment process quality. |
| Task Management Agent | `fixmejo-task-management-agent.zip` | Assigns and tracks team tasks. |

### Advanced Services (20)

| Agent | Zip file | What it does |
|---|---|---|
| Attendance Management Agent | `fixmejo-attendance-management-agent.zip` | Tracks attendance, leave and late-coming reports. |
| Business Strategy Agent | `fixmejo-business-strategy-agent.zip` | Supports growth planning and strategic decisions. |
| Campus Placement Agent | `fixmejo-campus-placement-agent.zip` | Plans and runs campus placement drives. |
| Candidate Engagement Agent | `fixmejo-candidate-engagement-agent.zip` | Keeps candidates engaged until joining. |
| Career Guidance Agent | `fixmejo-career-guidance-agent.zip` | Guides job seekers on career choices and next steps. |
| College Partnership Agent | `fixmejo-college-partnership-agent.zip` | Builds partnerships with colleges for talent pipelines. |
| Competitor Analysis Agent | `fixmejo-competitor-analysis-agent.zip` | Analyses competing recruitment agencies. |
| Complaint Resolution Agent | `fixmejo-complaint-resolution-agent.zip` | Handles candidate and employer complaints. |
| Customer Relationship Management Agent | `fixmejo-customer-relationship-management-agent.zip` | Maintains CRM records, follow-ups and customer pipelines. |
| Document Management Agent | `fixmejo-document-management-agent.zip` | Organises and tracks candidate and business documents. |
| Fraud Detection Agent | `fixmejo-fraud-detection-agent.zip` | Spots fake resumes, fake jobs and suspicious activity. |
| HR Performance Analyst | `fixmejo-hr-performance-analyst.zip` | Analyses recruiter and HR team performance. |
| Job Description Generator Agent | `fixmejo-job-description-generator-agent.zip` | Writes clear, professional job descriptions. |
| Lead Generation Agent | `fixmejo-lead-generation-agent.zip` | Generates employer and candidate leads. |
| Market Research Agent | `fixmejo-market-research-agent.zip` | Researches hiring market, demand and industry trends. |
| Recruitment Analytics Agent | `fixmejo-recruitment-analytics-agent.zip` | Analyses recruitment funnel and conversion data. |
| Recruitment Freelancer Management Agent | `fixmejo-recruitment-freelancer-management-agent.zip` | Manages freelance recruiters: onboarding, targets, payouts. |
| Resume Analysis Agent | `fixmejo-resume-analysis-agent.zip` | Reviews resumes and suggests ATS-friendly improvements. |
| Salary Benchmarking Agent | `fixmejo-salary-benchmarking-agent.zip` | Benchmarks salaries by role, city and experience. |
| Training & Development Agent | `fixmejo-training-development-agent.zip` | Plans training for recruiters, HR staff and candidates. |

---

## Example prompts

- *"Create a Facebook and Instagram job post for 50 warehouse staff in Dubai."*
- *"Screen these 30 resumes against this job description and shortlist the top 5."*
- *"Write a WhatsApp reminder for candidates joining on Monday, in Tamil and English."*
- *"Prepare a weekly MIS report from this data."*
- *"Which agent should I use to follow up on unpaid employer invoices?"*

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Upload fails in Claude.ai | Upload one agent zip at a time, not the big bundle. Check you have a paid plan and Code execution is ON. |
| Skill does not seem to run | Make sure the skill toggle is ON, then start a **new chat**. |
| Zip will not unzip | Download it again. Use your phone's Files app or any unzip tool. |
| Wrong language in replies | Write your request in the language you want, or say "reply in <language>". |
| Need a different country's rules | Say the country in your request. Always confirm legal points with a local professional. |

---

## Responsible use

- The agents give **general guidance only**. They do not replace legal, tax or HR professionals.
- Do not use them to discriminate by gender, age, religion, caste, race, nationality or disability.
- Never ask candidates for money. Keep candidate data private and follow your local data-protection law.
- Anything that sends messages, spends money or changes records should be **approved by a person first**.

---

## About the creator

**Created by Fixmejo / Softwo

**Founder and CEO:** Yashwanthan MJ

Fixmejo is a job placement and HR recruitment company in India that helps job seekers find work and helps employers hire faster. These agents are the AI tools we use and now share with everyone.

Found a problem or have an idea? Open an **Issue** or a **Pull request** on this repository.

Softwo A Fixmejo Company
<img width="2969" height="857" alt="1000330614" src="https://github.com/user-attachments/assets/1c2faac9-0066-4dfb-8653-66e02eaaa255" />
