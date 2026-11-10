# Project Overview: Oshanak Career Intelligence (1394–1405)

## 1. Executive Mission
The **Oshanak Career Intelligence & Professional History Reconstruction** project is an enterprise-grade forensic reconstruction of the 11-year career of **Mehdi Bagheri** at **Oshanak (Haft Retail Group)** from Khordad 1394 through Aban 1405 (June 2015 – November 2026).

Rather than relying on subjective memory or unverified CV claims, this repository was constructed by analyzing **64,231 corporate emails** and **81,070 attachment records** using automated forensic pipelines and SQLite database modeling.

---

## 2. Enterprise Context: Oshanak & Haft Retail Chain
Oshanak operates **Haft Stores (فروشگاه‌های زنجیره‌ای هفت)**, one of Iran's largest discount supermarket chains with:
- **1,000+ retail branches** distributed nationwide across all provinces.
- **Tens of millions of retail transactions** processed annually.
- A high-complexity IT ecosystem featuring:
  - **ERP:** Microsoft Dynamics AX 2012 R3.
  - **POS Systems:** Microsoft Dynamics Retail POS (ePOS) and Modern POS architectures.
  - **Database Infrastructure:** Microsoft SQL Server Enterprise Edition clusters (Always On Availability Groups, OLTP replication, multidimensional BI).
  - **Fiscal Integration:** High-throughput integration with the National Taxpayer Portal (سامانه مودیان) and Trusted Tax Service Providers (TSP).
  - **B2B & E-Commerce:** Supplier Portal (B2B) and SnappMarket online fulfillment integrations.

---

## 3. Forensic Reconstruction Methodology
The project followed a rigorous 5-stage engineering lifecycle:
1. **Extraction (Strict Read-Only MAPI):** Email metadata, recipient headers, folder locations, timestamps, and attachment signatures were parsed into structured memory without modifying mailbox states.
2. **Relational Modeling:** Ingestion into a dedicated SQLite database (`career_intelligence.db`) with relational integrity across emails, senders, projects, attachments, and human capital records.
3. **Forensic Reconciliation:** Mathematical audit proving zero missing records ($48,422\text{ Received} + 15,809\text{ Sent} = 64,231\text{ Total}$).
4. **Qualitative & Human Capital Discovery:** Systematic extraction of hiring decisions, onboarding programs, technical bootcamps, and cashier training initiatives.
5. **Sanitization & Packaging:** Stripping sensitive corporate secrets, hashing artifacts with SHA-256, and formatting for AI ingestion.

---

## 4. Key Career Milestones
- **Khordad 1394:** Joined Oshanak as Senior IT Specialist (Gilan & Northern Region).
- **1395–1397:** Expanded scope to Mazandaran and Qazvin; established Northern Regional IT Operations and hired regional specialists.
- **1398–1400:** Promoted to Senior Retail Systems Specialist & Enterprise DBA at Central Headquarters (Tehran); led nationwide COVID-19 business continuity and automated POS deployment.
- **1401–1403:** Led the National Taxpayer Compliance Project (سامانه مودیان) achieving 99.8% successful transmission of millions of invoices; orchestrated OLTP3 database separation from Golestan Holding.
- **1404–1405:** Directed enterprise architecture, Always On performance tuning, B2B supplier integration, and SRE operations across 1,000+ branches.
