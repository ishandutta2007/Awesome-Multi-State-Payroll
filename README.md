# Awesome-Multi-State-Payroll

# Top Multi-State Payroll Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Multi-State Payroll Processing, Withholding Tax Engines, Statutory Filings & Distributed Workforce Compliance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Multi-State Payroll**. These systems automate gross-to-net wage calculations across multiple states and jurisdictions, handle multi-state income tax withholding and unemployment insurance (SUTA/FUTA), generate W-2/941/1099 forms, and manage direct deposits for distributed teams.

**Examples** include Rippling Multi-State Payroll, Gusto, Paychex Flex, ADP Workforce Now, OnPay, QuickBooks Payroll, Justworks, TriNet, Paycor, and Paylocity (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted HRMS and payroll suites, regulation-driven multi-jurisdiction payroll engines, statutory tax bracket datasets, NACHA ACH file generators, and payroll microsimulation libraries — ideal for finance teams, HR engineers, and developers building transparent, vendor-independent payroll infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Rippling Multi-State Payroll](https://rippling.com)**  
  Automated multi-state payroll platform that dynamically updates state and local tax rules, registrations, and filings based on employee work and home locations.

- **[Gusto](https://gusto.com)**  
  Full-service cloud payroll and HR suite supporting automated tax filings and multi-state remote employee compliance across all 50 US states.

- **[Paychex Flex](https://paychex.com)**  
  Scalable payroll and HCM platform featuring multi-jurisdiction tax administration, labor compliance alerts, and flexible pay options.

- **[ADP Workforce Now](https://adp.com)**  
  Enterprise-grade HCM and multi-state payroll solution built for complex multi-entity, multi-state, and global workforce tax compliance.

- **[OnPay](https://onpay.com)**  
  Cloud payroll software offering unlimited pay runs, multi-state tax filings, and specialized compliance support for distributed teams.

- **[QuickBooks Payroll](https://intuit.com)**  
  Integrated small-business payroll system providing automated federal and multi-state tax calculations, e-filings, and accounting ledger sync.

- **[Justworks](https://justworks.com)**  
  PEO and payroll platform simplifying multi-state employment taxes, workers' compensation, and benefits administration under one roof.

- **[TriNet](https://trinet.com)**  
  Full-service PEO offering multi-state payroll processing, HR compliance expertise, and enterprise-level employee benefits.

- **[Paycor](https://paycor.com)**  
  Mid-market HCM and payroll suite with multi-state tax compliance engines, earned wage access, and workforce analytics.

- **[Paylocity](https://paylocity.com)**  
  Cloud payroll and talent management platform supporting multi-state tax reciprocity, automated garnishments, and mobile self-service.


## Open-Source GitHub Projects

- **[PayrollEngine](https://github.com/Payroll-Engine/PayrollEngine)**  
  Open-source, API-first framework for regulation-driven payroll applications — multi-tenant, multi-country, and multi-jurisdiction with test-driven rule layers.

- **[Frappe HR](https://github.com/frappe/hrms)**  
  Comprehensive open-source HR and payroll suite supporting configurable salary structures, regional income tax slabs, off-cycle runs, and ERPNext ledger sync.

- **[Horilla](https://github.com/horilla/horilla-hr)**  
  Free, self-hosted Django HRMS featuring automated salary processing, tax deductions, attendance integration, and payslip generation.

- **[Dedukto](https://github.com/TshepisoJafta/Dedukto)**  
  Open-source multi-jurisdiction gross-to-net payroll calculation engine built on n8n with US federal/state tax brackets, PDF payslips, and an MCP server.

- **[OpenHRMS](https://github.com)**  
  Modular open-source HRMS and batch payroll management suite built on Odoo with customizable salary rules, leave deductions, and timesheet integration.

- **[TimeTrex Community Edition](https://github.com)**  
  Established open-source workforce management platform combining time and attendance tracking with multi-jurisdiction payroll processing.

- **[PolicyEngine](https://github.com)**  
  Open-source Python microsimulation engine modeling US federal and all 50-state income and payroll tax rules via REST APIs and web calculators.

- **[OpenFisca](https://github.com)**  
  Legislative calculation engine enabling developers to express statutory payroll tax rules and employer contributions as testable Python modules.

- **[OpenBooks](https://github.com)**  
  Open-source business and accounting suite featuring localized payroll packs with statutory calculations, remittances, and filing workpapers across 14 countries.

- **[JantaHR](https://github.com)**  
  Self-hosted open-source HR and payroll platform supporting regional professional tax slabs, statutory deductions, bank advice files, and compliance due-date tracking.

- **[Frappe India Payroll](https://github.com/frappe/india-payroll)**  
  Official open-source Frappe HR extension automating state-wise professional tax slabs, labour welfare funds, provident fund ceilings, and statutory returns.

- **[Hafta](https://github.com)**  
  Open-source payroll and attendance management web application built with Python Flask and Vue for streamlined salary disbursement.

- **[NachaLibre](https://github.com)**  
  Open-source CSV-to-NACHA ACH file generator for creating direct deposit bank batch files from self-hosted payroll runs.

- **[irs-941-w2-futa-cli](https://github.com)**  
  Zero-dependency JavaScript CLI utility for reconciling federal Form 941, W-2 wages, OASDI caps, and state FUTA credit reductions.

### Additional Strong Open-Source Options

- **[Employer Payroll Tax Calculators](https://github.com/topics/employer-taxes)** for modeling employer FICA, FUTA, and state unemployment (SUTA) liabilities.
- **[Payroll Tax Bracket Open Datasets](https://github.com/topics/payroll-tax)** providing machine-readable CSV and JSON statutory withholding tables across jurisdictions.
- **[PHPHR Open-Source Edition](https://github.com/topics/payroll-management-system)** for lightweight PHP/MySQL self-hosted employee, attendance, and payroll management.
- **[Odoo Community Payroll Localization Modules](https://github.com)** for regional statutory accounting and multi-company payroll journal entries.
- **[Supabase / PostgreSQL Payroll Schemas](https://github.com/topics/payroll-management-system)** for developers building custom multi-tenant payroll backends.

**Frameworks for building custom systems**: Combine **PayrollEngine** or **Frappe HR / ERPNext** with **PolicyEngine**, **NachaLibre** (for ACH direct deposits), and **n8n** workflows for a complete, auditable multi-state payroll stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-state payroll processing must comply with federal IRS rules, state Department of Revenue withholding laws, SUTA unemployment regulations, and NACHA banking standards.
- Self-hosted open-source payroll tools require regular statutory tax table updates, strict PII encryption, and authorized e-filing transmitters for government submissions.

---

**Made for finance leaders, payroll administrators, HR engineers, and open-source builders.**  
Let's make multi-state payroll processing more transparent, auditable, and open.
