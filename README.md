# CSDM 5.0 Purifier

A scoped ServiceNow application designed to automate CMDB data quality auditing, compliance validation, and bulk remediation against Common Service Data Model (CSDM) 5.0 standards.

## Key Security & Governance Capabilities
- **Automated Data Integrity Auditing:** Runs scheduled validation checks across 9,000+ Configuration Item (CI) records to detect orphaned assets, unmapped dependencies, and compliance drift.
- **Compliance Reporting & Alerting:** Surfaces real-time health metrics on executive dashboards and triggers event-driven notifications when critical CMDB integrity thresholds are breached.
- **Bulk Remediation ("Quick Purify"):** Provides controlled UI Actions and server-side Script Includes to standardize and remediate non-compliant CI records with full audit traceability.

## Architecture & Technical Components
- **Platform:** ServiceNow (Scoped Application Architecture)
- **Server-Side Logic:** Script Includes, Business Rules, Scheduled Jobs (`GlideRecord`)
- **Automation & UI:** Flow Designer, UI Actions, UI Policies, Compliance Dashboards
- **Testing & Governance:** Automated Test Framework (ATF) test suites and Update Set packaging

## Author
**Olukayode (Kay) Ajisola**  
ServiceNow Certified System Administrator (CSA) | Certified ISO/IEC 27001 Lead Implementer | Certified Applied AI Associate (AIAC)
