# Importance of Patch Management

## Introduction

According to **NIST SP 800-40 Rev. 4**, patch management is the process of identifying, prioritizing, acquiring, installing, and verifying the installation of patches, updates, and upgrades throughout an organization. The purpose of patch management is to reduce security risks by fixing vulnerabilities before attackers can exploit them. These are the five essential activities that NIST recommends.

Patch management has a huge role in the vulnerability management lifecycle. The lifecycle starts when a vulnerability is discovered. Then, it is assessed to determine how severe it is and how it could affect an organization's assets. After that, the software vendor develops and releases a security patch. Organizations then identify the affected systems, test the patch, install it, and verify that the installation was successful. The final stage is validation and monitoring, where systems are scanned again to confirm that the vulnerability has been removed and to make sure no new security issues have been introduced. This shows that patch management is the remediation stage of the vulnerability management lifecycle.

---

## Why Patches Matter

All software has vulnerabilities. That's why there are researchers who look for them, and after these vulnerabilities are discovered, vendors release patches. If these patches are not installed, attackers will find the vulnerabilities and exploit them. This is why CVE is so important.

Common Vulnerabilities and Exposures (CVE) is a dictionary, or naming system, that has a collection of publicly disclosed security flaws. The mission of this program is to have a record for each vulnerability discovered. In this record, the vulnerability is defined, identified and given a brief description.

The CVE record lifecycle consists of:

1. **Discover:** someone discovers a new vulnerability.
2. **Report:** the discoverer reports the vulnerability to a CVE Program partner.
3. **Request:** the CVE Program partner assigns a CVE ID to the discovered vulnerability.
   - A CVE ID is unique to every vulnerability, and it has the following format: CVE prefix + year + arbitrary digits. The year section is not the year it was discovered in, but the year it was published.
4. **Reserve:** this is the first state of the CVE record. It means that CVE stakeholders are using the CVE ID for early-stage vulnerability coordination and management, but the CVE Numbering Authority (CNA) is not yet ready to publicly disclose the vulnerability.
5. **Submit:** the program partners submit the details, like the impact, vulnerability type and root cause.
6. **Publish:** this is the last step of the lifecycle. They publish the record of the vulnerability, which is the descriptive data about a vulnerability associated with a CVE ID.

Now we will take a look at famous real-world breaches caused by unpatched systems.

### WannaCry Ransomware Attack (2017)

**MITRE ATT&CK:** Exploitation of Remote Services (T1210)

This is one of the most famous attacks caused by weak patch management. On May 12, 2017, a vulnerability in Microsoft Server Message Block version 1 (SMBv1) was exploited. The vulnerability, identified as **CVE-2017-0144**, allowed threat actors to execute malicious code remotely on vulnerable Windows systems. Microsoft had already released the **MS17-010 security update on March 14, 2017**, nearly two months before the attack. However, many organizations had not installed the patch, leaving their systems exposed.

WannaCry was not only ransomware but also behaved like a worm. When a computer was infected, WannaCry encrypted the victim's files and demanded a payment in Bitcoin, while spreading automatically to other unpatched computers on the same network. This malware infected more than 200,000 computers across 150 countries.

### Equifax Breach (2017)

**MITRE ATT&CK:** Exploit Public-Facing Application (T1190)

In 2017, a huge security breach happened at Equifax, where the hackers stole the PII of nearly 150 million people from Equifax's databases. The attackers got in through a known vulnerability in **Apache Struts (CVE-2017-5638)**, a web application framework used by Equifax's online dispute portal. A patch for this vulnerability was released in **March 2017**, but Equifax did not apply it, and the attackers exploited it in May 2017.

The attackers gained unauthorized access via the internet to the online dispute portal, which maintained documents used to resolve consumer disputes. These dispute resolution documents contained PII. Then the attackers located additional servers and login credentials and kept extracting data for 76 days while remaining hidden. They slowly extracted data from 51 databases.

Unpatched systems cause a huge threat to a company. They result in financial losses to restore systems and files, and potential harm to the organization's reputation. They also harm the customers or vendors, by having their PII stolen.

---

## Consequences of Not Patching

### Damage to Reputation

Customers expect organizations to protect their personal information. A breach caused by poor patch management can damage an organization's reputation, reduce customer confidence, and lead to the loss of business opportunities.

### Operational Downtime

Attacks may force organizations to shut down for a period of time, which delays services and business operations. This also reduces customers' trust.

### Compliance Violations

Many security frameworks require organizations to keep systems updated with security patches. Failing to do this may result in legal action.

### Financial Losses

- Incident response and forensic investigations
- System recovery and restoration
- Business downtime
- Lost productivity
- Legal expenses
- Compensation to affected customers
- Ransom payments

### Real-World Statistics

Equifax agreed to a **settlement of at least $575 million, and up to $700 million**, with the U.S. Federal Trade Commission, the Consumer Financial Protection Bureau, and 50 U.S. states and territories, because it failed to protect consumers' personal information after an unpatched vulnerability was exploited.

According to the **IBM Cost of a Data Breach Report 2025**, the **global average cost of a data breach is USD $4.44 million**. The report also found that organizations using AI-powered security and automation saved an average of **USD $1.9 million** per breach compared with organizations that did not use these technologies. These findings show that investing in proactive security measures, including timely patch management, can significantly reduce the financial impact of cyber incidents.

---

## Patch Management Lifecycle

The lifecycle consists of five stages:

1. **Discovery:** this is when organizations discover the vulnerability and run security audits to identify the assets, software and libraries that are at risk.
2. **Assessment:** evaluate the severity of each vulnerability using factors such as CVSS score, exploit availability, asset criticality, and business impact to determine patch priority.
3. **Testing:** testing should be planned before implementing the patch. Organizations should do preparatory activities such as acquiring, validating, and testing patches for the vulnerable software, and deploying additional security controls to protect the vulnerable software in the meantime. They prioritize the patch, then schedule a deployment and test it to reduce operational risk.
4. **Deployment:** after the patch is tested, several other factors affect its deployment:
   - The type of software being updated (e.g., firmware, operating system [OS], application)
   - The asset platform type (e.g., IT, OT, IoT, mobile, cloud, virtual machine [VM], containers)
   - Platform traits, such as managed/unmanaged asset, virtualized or not, and containerized or not
   - Environmental limitations
5. **Verification:** check that systems are working and functioning well, and most importantly, keep monitoring them.

---

## Prioritizing Patches with the CISA KEV Catalog

Organizations usually have more patches to install than time to install them, so they need to decide which ones come first. One of the best tools for this is the **Known Exploited Vulnerabilities (KEV) catalog** from the Cybersecurity and Infrastructure Security Agency (CISA).

The KEV catalog is a list of vulnerabilities that attackers are actually exploiting in real attacks, not just vulnerabilities that could be exploited in theory. Each entry has the CVE ID, the affected product, a short description, the action that needs to be taken, and a due date for U.S. federal agencies to fix it.

This helps organizations prioritize because:
* A vulnerability that is in the KEV catalog is being used by attackers right now, so it should be patched before others, even if its CVSS score is lower.
* It saves time, because security teams can compare their asset inventory with the catalog and quickly see which of their systems are at real risk.
* The vulnerabilities behind WannaCry (CVE-2017-0144) and Equifax (CVE-2017-5638) were being actively exploited, which is exactly the kind of vulnerability the KEV catalog tracks and that should be patched first.

---

## Best Practices

* Maintain a complete inventory of all hardware and software.
* Monitor for newly released vulnerabilities and patches.
* Identify risks and prioritize patches depending on the risk.
* Test patches.
* Deploy the patch.
* Verify the installation.
* Keep monitoring, document and improve the process.

---

## Challenges

Here are some challenges that organizations might face when deploying patches:

1. **Legacy systems:** these are systems that have not been updated and may not support current security updates. This problem could be solved by isolating them and restricting access to them.
2. **Downtime concerns:** when installing patches, some business delays could happen, and organizations don't want that to happen. We could fix this problem by scheduling maintenance windows to minimize disruptions.
3. **Testing patches:** some patches are incompatible with systems, so organizations need a testing environment before deploying the patch.
4. **Large and complex working environments:** these organizations have to manage thousands of devices across different places, so they should maintain accurate asset inventories and use centralized management platforms to deploy patches consistently.

---

## Key Takeaways

* Most big breaches caused by unpatched systems, like WannaCry and Equifax, happened even though the patch was already available, so the problem is usually not the patch but not installing it in time.
* An accurate asset inventory is the first step, because you can't patch a system you don't know you have.
* Patches should be prioritized by real risk, using the CVSS score, the CISA KEV catalog and how critical the asset is.
* Patch management is a continuous process, not a one-time task: monitor, patch, verify and repeat.

---

## References

Cybersecurity and Infrastructure Security Agency. (n.d.). *Known Exploited Vulnerabilities Catalog*. https://www.cisa.gov/known-exploited-vulnerabilities-catalog

Federal Trade Commission. (2019, July 22). *Equifax to pay $575 million as part of settlement with FTC, CFPB, and states related to 2017 data breach*. https://www.ftc.gov/news-events/news/press-releases/2019/07/equifax-pay-575-million-part-settlement-ftc-cfpb-states-related-2017-data-breach

IBM. (2025). *Cost of a data breach report 2025*. https://www.ibm.com/reports/data-breach

Microsoft Security Response Center. (2017). *Microsoft Security Bulletin MS17-010*. https://msrc.microsoft.com/

National Institute of Standards and Technology. (2022). *Guide to enterprise patch management planning: Preventive maintenance for technology* (Special Publication 800-40 Rev. 4). https://doi.org/10.6028/NIST.SP.800-40r4

National Institute of Standards and Technology. (n.d.). *National Vulnerability Database*. https://nvd.nist.gov/

The MITRE Corporation. (n.d.). *Common Vulnerabilities and Exposures (CVE)*. https://www.cve.org/

U.S. Government Accountability Office. (2018). *Data protection: Actions taken by Equifax and federal agencies in response to the 2017 breach*. https://www.gao.gov/products/gao-18-559
