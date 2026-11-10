# Operational Instructions & Prompt Templates for AI Agents

This document provides ready-to-use prompt templates for downstream AI agents consuming this repository.

---

### Template 1: Generate an Executive C-Level Resume (CIO / CTO / IT Director)
```text
Act as an Executive Resume Strategist. Using the verified context in 09_AI_CONTEXT/MASTER_CONTEXT.md and CAREER_FACTS.md:
Draft an executive resume for Mehdi Bagheri tailored for a Chief Information Officer (CIO) or Head of Enterprise Technology role in a large retail or financial enterprise.
Emphasize:
1. His 11-year leadership at Oshanak (Haft Retail Group), scaling IT operations across 1,000+ stores.
2. The National Taxpayer Compliance (Samaneh Moadian) project achieving 99.8% success across tens of millions of invoices.
3. Decoupling the enterprise OLTP3 database with zero store downtime.
4. Human capital leadership: hiring regional IT leads, conducting the Rasht bootcamp, and training 1,500+ retail users.
Maintain a high-impact, quantified executive tone with no unverified claims.
```

---

### Template 2: Generate an Enterprise SQL Server DBA & Data Architect Resume
```text
Act as a Senior Database Engineering Specialist. Ingest 06_SKILLS/TECHNICAL_SKILLS_MATRIX.xlsx and 03_PROJECTS/DETAILED_PROJECT_PROFILES.md:
Draft a specialized technical resume emphasizing Mehdi Bagheri's deep competencies in:
- SQL Server Enterprise (2012–2019) DBA administration, Always On Availability Groups, and multi-terabyte maintenance.
- Complex OLTP database decoupling and high-performance T-SQL query optimization for sub-second retail checkout.
- Automated PowerShell infrastructure scripting and DR cutover planning.
Format with a Core Competencies Matrix, Professional Experience with bullet points quantified by impact, and Technical Stack summary.
```

---

### Template 3: Prepare STAR-Method Behavioral Interview Responses
```text
Act as an Executive Interview Coach. Review 08_CAREER_DOCUMENTS/INTERVIEW_PREPARATION.md and 04_HUMAN_CAPITAL/TEAM_BUILDING_AND_MANAGEMENT.md:
Prepare a comprehensive STAR-format response (Situation, Task, Action, Result) for the following executive interview question:
"Describe a time when you had to align technical implementation with strict national regulatory compliance under severe financial risk."
Ensure the response highlights Mehdi's leadership in the Samaneh Moadian project, the TSP integration architecture, the asymmetric digital signature engine, and the resulting 99.8% compliance rate.
```

---

### Template 4: Draft an Enterprise Architecture Case Study
```text
Review 03_PROJECTS/DETAILED_PROJECT_PROFILES.md [PRJ-02 & PRJ-03]:
Write an enterprise architecture case study titled:
"Decoupling Core Retail Transaction Engines and Automating Nationwide Deployments in a 1,000-Branch Supermarket Chain."
Structure the document into:
1. Executive Summary & Business Challenges
2. Technical Architecture & Constraints
3. Engineering Solutions (Database cutover, PowerShell XML generation)
4. Quantified Business Outcomes (Zero downtime, 98% reduction in rollout time)
```
