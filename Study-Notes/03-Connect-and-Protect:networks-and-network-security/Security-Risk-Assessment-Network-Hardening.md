# Security Risk Assessment: Network Hardening

This activity was completed as part of the Google Cybersecurity Professional Certificate. The scenario is summarized in my own words, and the analysis and recommendations below are my own work. Original course-provided materials are not included.

| | |
|---|---|
| **Course** | Connect and Protect: Networks and Network Security |
| **Type** | Security risk assessment report |
| **Focus** | Network hardening |
| **Skills practiced** | Identifying vulnerabilities, choosing hardening tools and methods, explaining recommendations |

---

## 1. Scenario

I work as a security analyst for a social media organization that recently had a major data breach, exposing customers' personal information such as names and addresses. The organization wants strong network hardening practices that can be performed consistently to prevent future attacks.

My task is to write a security risk assessment that recommends up to three hardening tools or methods, and to explain why they are effective and how often they should be done.

---

## 2. My analysis notes

### Assessing the situation
The social media organization experienced a data breach caused by undetected vulnerabilities. We discovered 4 major vulnerabilities:
- The organization's employees share passwords.
- The admin password for the database is set to the default.
- The firewalls do not have rules in place to filter traffic coming in and out of the network.
- Multifactor authentication (MFA) is not used.

### Main goal
To implement strong network hardening practices that can be performed consistently to prevent attacks and breaches in the future.

### Notes
- A firewall allows or blocks traffic based on a set of rules.
- The primary goal is to protect assets, such as SSNs, PII and SPII.
- Common strategies to manage risks: acceptance, avoidance, transference and mitigation.
- A firewall will help stop traffic from untrusted network resources.

---

## 3. Security risk assessment report

### Section 1: Select up to three hardening tools and methods to implement

The most suitable security hardening tasks for this situation are:

1. **Firewall maintenance:** updates and regular checks to stay ahead of potential threats.
2. **Multifactor authentication (MFA):** employees will verify themselves in 2 or more ways to access a system or a network, for example with biometrics.
3. **Password policies:** this plays an important role, because having weak, repeated or default passwords is a huge risk to the organization.

### Section 2: Explain your recommendations

- **Firewall maintenance** is very important, since it stops unwanted or untrusted traffic from flowing in. They should place the rules and maintain them. It could also protect against DoS/DDoS attacks.

- **MFA** is another crucial security measure for this situation, because it provides an extra layer of protection. It is very easy to set up and maintain, and it works as a second line of defense against brute force attacks. We could also implement a rule for the number of login attempts, to stop after 3 tries.

- Lastly, **implementing password policies** has a major role, since they were using default passwords, and it strengthens security. This also protects against brute force attacks.

---

## 4. What I learned

_To add._
