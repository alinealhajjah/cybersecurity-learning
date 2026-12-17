# Security Audit: Botium Toys

This security audit was completed as part of the Google Cybersecurity Professional Certificate. The scenario is summarized in my own words, and the analysis, findings, and recommendations presented here reflect my completed work. Original course provided materials are not included.

| | |
|---|---|
| **Course** | Play It Safe: Manage Security Risks |
| **Type** | Internal security audit (controls and compliance) |
| **Frameworks used** | NIST Cybersecurity Framework (CSF), PCI DSS, GDPR, SOC 1 / SOC 2 |
| **Skills practiced** | Risk assessment, control evaluation, compliance review, writing recommendations |

---

## 1. Scenario

Botium Toys is a small U.S. toy company with one physical location (offices, a storefront and a warehouse) and a growing online store that sells to customers in the U.S. and the E.U. As the business grew, the IT department's work grew with it, and the IT manager decided an internal audit was needed to understand where the company's security stands.

My role: a security analyst on the IT team, reviewing the IT manager's risk assessment and deciding which controls and compliance practices Botium Toys already has and which are missing.

**Scope:** the whole security program, meaning every asset plus the internal processes and procedures around controls and compliance.

**Goal:** check the current assets and fill in a controls and compliance checklist that shows what needs to be added to improve the company's security posture.

### Assets in scope
- On-site office equipment and employee devices (computers, phones, remote workstations, peripherals, cameras)
- Products in the store and warehouse
- Business systems: accounting, telecom, database, security, e-commerce and inventory
- Internet access and the internal network
- Data storage and retention
- Legacy (end-of-life) systems that need manual monitoring

### What the risk assessment found
- **Overall risk score: 8 / 10 (high)**, mainly because of missing controls and weak compliance.
- Every employee can reach internally stored data, including cardholder data and customer PII/SPII.
- Customer credit card data is stored and processed internally **without encryption**.
- Least privilege and separation of duties are not in place. Leadership handles both day-to-day operations and payroll.
- Data integrity and availability controls exist.
- A firewall with defined rules is in place, and antivirus is installed and monitored.
- There is **no IDS**, **no disaster recovery plan** and **no backups** of critical data.
- A plan exists to notify E.U. customers within 72 hours of a breach, and privacy policies are documented and enforced.
- The password policy is weak, and there is no central password management system, so password resets slow people down.
- Legacy systems are monitored, but not on a schedule, and it is unclear how to intervene when something goes wrong.
- Physical security is solid: locks, up-to-date CCTV, and fire detection and prevention.

---

## 2. Key concepts

**Control categories**
- **Administrative / managerial:** policies and procedures that define how people handle data (for example: least privilege, password policy, disaster recovery plan).
- **Technical:** hardware and software that protect systems (for example: firewall, IDS, encryption, backups, antivirus).
- **Physical / operational:** protecting physical spaces and equipment (for example: locks, CCTV, fire systems).

**Control types**
- **Preventative:** stops an incident before it happens.
- **Detective:** spots an incident while it happens or after it happens.
- **Corrective:** restores things after an incident.
- **Deterrent:** discourages attackers from trying.

**Compliance standards**
- **PCI DSS:** protecting credit card data.
- **GDPR:** protecting the personal data of E.U. residents, including breach notification within 72 hours.
- **SOC 1 / SOC 2:** reports on an organization's controls around financial reporting, and around security, availability, integrity, confidentiality and privacy.

---

## 3. My task

1. Read the scope, assets and risk findings.
2. For each control, decide: **Does Botium Toys have this in place today?** (Yes / No)
3. For each compliance best practice, decide: **Does Botium Toys follow it today?** (Yes / No)
4. Explain each answer in one line.
5. Write recommendations the IT manager could share with stakeholders.

---

## 4. My answers

> Fill in with ✅ (yes) or ❌ (no), and explain each answer.

### Controls assessment

| Control | Category / type | In place? | Why |
|---|---|---|---|
| Least privilege | Administrative / Preventative | | |
| Disaster recovery plans | Administrative / Corrective | | |
| Password policies | Administrative / Preventative | | |
| Separation of duties | Administrative / Preventative | | |
| Firewall | Technical / Preventative | | |
| Intrusion detection system (IDS) | Technical / Detective | | |
| Backups | Technical / Corrective | | |
| Antivirus software | Technical / Corrective | | |
| Legacy system monitoring, maintenance and intervention | Technical / Preventative | | |
| Encryption | Technical / Deterrent | | |
| Password management system | Technical / Preventative | | |
| Locks (offices, storefront, warehouse) | Physical / Preventative | | |
| CCTV surveillance | Physical / Preventative, Detective | | |
| Fire detection and prevention | Physical / Detective, Preventative | | |

### Compliance checklist

**PCI DSS**

| Best practice | Followed? | Why |
|---|---|---|
| Only authorized people can see customer card data | | |
| Card data is handled and stored in a secure environment | | |
| Card data and transaction points are encrypted | | |
| Strong password management is in place | | |

**GDPR**

| Best practice | Followed? | Why |
|---|---|---|
| E.U. customer data is kept private and secure | | |
| Breach notification to E.U. customers within 72 hours is planned | | |
| Data is classified and inventoried | | |
| Privacy policies and procedures are enforced | | |

**SOC 1 / SOC 2**

| Best practice | Followed? | Why |
|---|---|---|
| User access policies exist | | |
| Sensitive data (PII/SPII) is kept confidential | | |
| Data is accurate, complete and validated (integrity) | | |
| Data is available only to the people authorized to use it | | |

### My recommendations

_Write 3–5 recommendations, starting with the highest risk._

-
-
-

---

## 5. What I learned

_Write this in your own words after finishing. For example:_
- _How I decided whether a control was "in place" when it only partly existed (like the password policy)_
- _Which single control fixed the most compliance gaps, and why_
- _How I would explain these risks to someone non-technical_
