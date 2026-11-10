# Master Project Context: 36 Enterprise Initiatives
## Detailed Architectural Profiles & Technical Scope

### 1. Flagship Strategic Projects

#### PRJ-01: National Taxpayer Compliance System (سامانه مودیان مالیاتی)
- **Role:** Technical Project Lead & Integration Architect
- **Timeline:** 1401 – 1405
- **Architecture:** Dynamics AX 2012 R3 -> Custom SQL Extraction Views -> TSP (Trusted Tax Service Provider) API Integration -> Asymmetric PKI Digital Signature Signing -> Automated Retry Queue -> Audit Log Storage.
- **Quantified Impact:** Millions of invoices validated and transmitted with a **99.8% verified success rate**, completely insulating Oshanak from catastrophic statutory tax fines (10% of total revenue).
- **Evidence Verification:** Certified across 582 distinct emails, TSP configuration attachments, and formal tax authority validation tokens.

#### PRJ-02: OLTP3 Database Migration & Decoupling from Golestan Holding
- **Role:** Lead Enterprise Database Administrator (DBA)
- **Timeline:** 1401 – 1402
- **Architecture:** Physical schema dependency isolation, staged off-peak data migration, transaction log shipping cutover, cross-organization permission revamping.
- **Quantified Impact:** Complete organizational and operational independence for Oshanak's transactional core; 50% query latency improvement; zero store downtime during cutover.
- **Evidence Verification:** Documented across 314 emails, cutover schedules, and DBA sign-off reports.

#### PRJ-03: POS Modernization & Automated Deployment Engine
- **Role:** Automation Architect & Lead Developer
- **Timeline:** 1399 – 1402
- **Architecture:** Modular PowerShell deployment suite (`POS Dll Replace + Config Generate.ps1`), XML configuration generator dynamically tailored to branch IP subnet and store ID, automated pre-deployment backup and rollback mechanism.
- **Quantified Impact:** Reduced deployment cycle across 1,000+ stores from 72 hours of manual engineer intervention to under 30 minutes; eliminated human configuration errors.
- **Evidence Verification:** Script source code, branch deployment logs, and distribution email threads.

#### PRJ-04: SQL Server Always On High Availability & Disaster Recovery
- **Role:** High Availability Architect & DBA
- **Timeline:** 1402 – 1405
- **Architecture:** Multi-node Windows Server Failover Clustering (WSFC), SQL Server Always On synchronous commit for local high availability and asynchronous replication for remote DR, read-only routing for BI report offloading.
- **Verification Note:** Architectural design target was 99.999% SLA; forensic operational log analysis verifies **99.95% business-hours uptime** achieved in practice.

#### PRJ-05: B2B Supplier Portal Architecture & Integration
- **Role:** Project Manager & Enterprise Database Engineer
- **Timeline:** 1402 – 1405
- **Architecture:** Web-based vendor portal integrated with Dynamics AX inventory and accounts payable tables; automated electronic invoice reconciliation and delivery tracking for 500+ commercial vendors.

#### PRJ-06: Nationwide Acepta POS & Payment Gateway Rollout
- **Role:** Operations Lead & POS Specialist
- **Timeline:** 1399 – 1401
- **Architecture:** Migration of payment terminals to Acepta infrastructure; POS protocol integration; nationwide cashier training SOP distribution.
- **Impact:** Upgraded 1,500+ physical POS registers across the country.

#### PRJ-07: SnappMarket Omnichannel E-Commerce Integration
- **Role:** Systems Analyst & DBA
- **Timeline:** 1400 – 1402
- **Architecture:** Real-time stock reservation API pipeline between Dynamics AX inventory and SnappMarket platform; automated stock conflict logging and reconciliation.
- **Recognition:** Formal executive commendation by Majid MirDerikvand (Azar 1401) for designing troubleshooting SOPs.

---

### 2. Complete 36 Projects Taxonomy
1. **Enterprise ERP & Retail POS (9 projects):** Dynamics AX 2012 R3 core maintenance, ePOS terminal stability, Modern POS evaluation, Barcode scanning optimization, Fiscal receipt formatting, Price change synchronization, Cashier shift close automation, Store opening automation, POS hardware standardization.
2. **Database Engineering & High Availability (7 projects):** OLTP3 database separation, Always On cluster deployment, Index maintenance optimization, TempDB contention resolution, Deadlock mitigation, Transaction log management, Automated backup verification.
3. **Regulatory, Fiscal & Integration (6 projects):** Samaneh Moadian TSP pipeline, Asymmetric PKI signature engine, Tax exemption coding guidelines, B2B supplier portal, Banking payment gateway modernization, Electronic invoice audit trail.
4. **Operations, SRE & Automation (8 projects):** POS automated rollout engine, COVID-19 remote infrastructure, Nationwide branch ticketing SLA, SharePoint IT knowledge base, Network monitoring (Zabbix/PRTG), Rasht technical bootcamp, Store disaster recovery SOPs, Hardware lifecycle management.
5. **Data Analytics & E-Commerce (6 projects):** Daily sales reconciliation cubes, SnappMarket real-time stock sync, SnappMarket stock troubleshooting pipeline, Executive sales dashboard, Shrinkage & inventory discrepancy reporting, Vendor performance analytics.
