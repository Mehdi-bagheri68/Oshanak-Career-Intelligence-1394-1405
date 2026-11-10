# Contributing & Audit Governance Guidelines

This repository represents an immutable, forensic-grade professional career intelligence repository for **Mehdi Bagheri**.

### Governance Rules for Modifications or Additions:
1. **Forensic Evidence Requirement:** No project claim, metric, or accomplishment may be added without mapping to an audited SQLite database `entry_id` or formal corporate document.
2. **Role Fidelity:** Professional contributions must be accurately classified:
   - *Architected / Designed:* Technical architecture and blueprint creation.
   - *Developed / Scripted:* Code, PowerShell automation, T-SQL scripting.
   - *Led / Managed:* Project planning, stakeholder coordination, and timeline delivery.
   - *Trained / Mentored:* Human capital development, bootcamps, and workshops.
   - *Supported / Participated:* Contributory operational support.
3. **Integrity & Checksum Verification:** Any update to documentation must be accompanied by recalculation of `FILE_CHECKSUMS_SHA256.txt` and updating `RELEASE_MANIFEST.csv`.
4. **Data Protection:** Under no circumstances should raw database files (`.db`), raw email archives (`.pst`/`.ost`), or plain credentials be committed.
