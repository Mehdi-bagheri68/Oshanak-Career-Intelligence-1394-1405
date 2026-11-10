# Security, Data Governance & Privacy Policy

### 1. Architectural Read-Only Guarantees
- The source data for this repository was analyzed under strict **READ-ONLY** isolation via Microsoft Outlook MAPI and read-only Python SQLite layers.
- Zero emails were sent, received, modified, flagged, moved, or deleted during the forensic reconstruction.
- Original PST/OST files remain pristine and untouched.

### 2. Privacy & Credential Sanitization
- All internal network passwords, service account credentials, SQL Server SA passwords, and encryption private keys have been strictly stripped or redacted.
- No third-party customer personal data or retail customer payment cardholder information (PAN/PIN) is stored in this repository.
- Operational metrics are aggregated at the enterprise level (e.g., store counts, transaction volumes, percentage availability).

### 3. Verification & Compliance
- An automated security scan is performed on every release to ensure that no `.db`, `.pst`, `.ost`, or credential strings exist in the release distribution.
- Refer to `10_RELEASE/SECURITY_SCAN_REPORT.md` for the latest verification report.
