# Social Engineering Attacks

## Introduction

Social engineering is one of the most common hacking techniques. It is a manipulation technique that exploits human error to gain access to private information. Human error is the result of trusting someone without question: the hacker creates an environment of false trust and lies to exploit as many people as possible.

To carry out social engineering, attackers follow a few tactics:
1. **Authority:** they impersonate individuals with power on purpose, because people are conditioned to respect and follow authority figures.
2. **Intimidation:** they do this by bullying and persuasion.
3. **Consensus:** for example, a threat actor might try to gain access to private data by telling an employee that other people at the company have given them access to the data in the past.
4. **Scarcity:** it is used to show that services are limited.
5. **Urgency:** the attacker persuades others to respond quickly and without questioning.
6. **Trust:** this is when an attacker builds an emotional relationship with the user so it can be exploited over time.

---

## Phishing

**MITRE ATT&CK:** Phishing (T1566)

Phishing is the use of digital communications to trick people into revealing sensitive data or deploying malicious software.

### Types of Phishing

- **Business email compromise (BEC):** a threat actor sends an email message that seems to be from a known source, making a request for information that looks legitimate, in order to obtain a financial advantage.
- **Spear phishing:** a malicious email attack that targets a specific user or group of users. The email seems to originate from a trusted source.
- **Whaling:** a form of spear phishing where a threat actor targets company executives to gain access to sensitive data.
- **Vishing:** the exploitation of electronic voice communication to obtain sensitive information or impersonate a known source.
- **Smishing:** the use of text messages to trick users in order to obtain sensitive information.

### Real-World Case Study: RSA (2011)

In March 2011, an RSA employee opened an email from their junk folder that contained a malicious Excel spreadsheet. This spreadsheet triggered an unpatched Adobe Flash zero-day exploit and installed a backdoor called Poison Ivy, allowing an elite Chinese cyber espionage unit to silently breach the network. They targeted RSA's secret keys, which generated the codes for millions of SecurID tokens. This incident showed that even a security company can be breached through one phishing email, and it pushed many organizations to rethink how they protect authentication systems.

### Real-World Case Study: Twitter (2020)

In July 2020, attackers used **vishing** to break into Twitter. They called Twitter employees while pretending to be from the company's IT department, and convinced them to enter their credentials into a fake login page. With these credentials, the attackers got access to Twitter's internal admin tools. They took over around 130 accounts, including those of well-known people like Barack Obama, Joe Biden and Elon Musk, and used them to post a Bitcoin scam. This shows that attackers don't always need technical hacking: a phone call and a convincing story were enough to get into one of the biggest social media companies.

### Prevention Methods

- Do not open links or attachments without verifying the sender.
- Do not reveal any personal or organizational information to anyone.
- Use multifactor authentication.
- Use any anti-phishing features offered by your web browser.

### How an Analyst Would Detect It

- Emails where the sender's display name doesn't match the actual email address, or the domain is slightly misspelled.
- Links that point to a different website than the text says, and attachments with macros or executable files.
- Employees reporting suspicious emails or calls, and login attempts from unusual locations right after a phishing email was received.

---

## Pretexting

Threat actors take advantage of the weakest point of your network, which is you. Pretexting is when a threat actor searches their victims' social media to collect information before making any move. When it is time to attack, they already know things about the victim's life. They make up a false story, or impersonate someone who is trustworthy to the victim, persuading them into revealing confidential information.

### Case Study: Hewlett-Packard (2006)

In 2006, Hewlett-Packard noticed that private information was being leaked from its board of directors, so the company, led by its chairwoman Patricia Dunn, hired private investigators to identify the source. The investigators used the pretexting method, pretending to be HP board members and journalists. Through these impersonations, they convinced phone companies to disclose confidential phone records without authorization. When the deception became public, it led to investigations by law enforcement, legal action, the resignation of Patricia Dunn, and increased awareness of the risks of social engineering. The incident became one of the most well-known real-world examples of pretexting, demonstrating how attackers can manipulate people into revealing sensitive information without using technical hacking methods.

### Prevention Methods

- Verify the identity of anyone requesting sensitive information.
- Never disclose passwords or confidential information without independent verification.
- Conduct regular employee security awareness training focused on impersonation attacks.

---

## USB Baiting

**MITRE ATT&CK:** Replication Through Removable Media (T1091)

A threat actor strategically leaves a USB stick with malware for an employee to find and plug in, unknowingly infecting the network. This often comes with a physical social engineering attack, which is when a threat actor impersonates an employee, customer or vendor to get unauthorized access to a location.

### Prevention

- For this type of attack, you have to be aware of your surroundings, so it is advised to be suspicious of random visits from customers or vendors.
- Do not use USBs that are not yours or that you don't know where they came from.
- Be alert for any suspicious or unusual activity.

### Case Study: Credit Union USB Drop Experiment (2006)

One of the most famous baiting examples is the credit union USB drop experiment in 2006. A security consultant was doing an authorized penetration test, so he scattered 20 USB flash drives infected with a harmless Trojan in the employee parking lot and smoking areas. Employees found 15 out of the 20 USBs, and all of them were plugged into company computers. The malware successfully collected information like usernames, passwords and computer information.

---

## Quid Pro Quo

Quid pro quo means "something for something," just like a transaction: if you do this, I will do something for you in return. An attacker will act like IT support and keep calling people to find someone who actually has a problem. Once they find a victim, they give them malicious instructions. When executed, these instructions compromise the victim's computer. The attacker can install malware or collect information.

### Prevention Methods

- Be careful with calls from unknown numbers, especially if the caller says they are from IT support.
- Try to identify the person who is talking to you.
- Do not give any information about yourself.
- Make sure to contact the company's IT support team through the official company website or internal contact details.

---

## Social Engineering Attack Comparison

| Attack | Primary Target | Attack Type | Psychological Lever Exploited | Best Countermeasures |
|--------|----------------|-------------|-------------------------------|----------------------|
| **Phishing** | General users and employees | Fraudulent emails, messages, websites, or phone/text communications to steal credentials or deliver malware | **Urgency, fear, trust, curiosity** | Verify the sender before opening links or attachments, use multifactor authentication (MFA), avoid sharing sensitive information, enable anti-phishing protection |
| **Pretexting** | Employees and individuals with access to sensitive information | Impersonation using a fabricated identity or scenario to obtain confidential information | **Trust, authority, helpfulness** | Verify identities before sharing information, never disclose passwords or confidential data without independent verification, provide employee security awareness training |
| **USB Baiting** | Employees with physical access to company computers | Physical social engineering using infected USB devices left in public areas | **Curiosity, temptation** | Never connect unknown USB devices, report suspicious devices, educate employees, restrict USB access through security policies |
| **Quid Pro Quo** | Employees seeking technical support or assistance | Offering a service or benefit in exchange for information or system access | **Reciprocity (something for something), trust, authority** | Verify the caller's identity, contact the official IT department through trusted channels, never follow unsolicited instructions, avoid sharing sensitive information |

---

## Organizational Recommendations

- Employees should be trained to tell scam calls apart from legitimate ones.
- Employees should be trained to spot malicious links before opening them.
- Employees should have situational awareness in their work environment.
- Employees should learn to identify the person they are communicating with, to make sure it's not an attacker.
- They should not give any personal or organizational information.

---

## Key Takeaways

- Social engineering targets people, not systems, so technical controls alone are not enough: security awareness training is just as important.
- Most of these attacks use the same psychological levers, like urgency, authority and trust, so learning to recognize those levers helps against all of them.
- Verifying identity through a separate, trusted channel (calling back on an official number, checking with IT) stops most of these attacks.
- MFA reduces the damage when credentials are stolen, like in the Twitter case.

---

## References

Cybersecurity and Infrastructure Security Agency. (2021, February 1). *Avoiding social engineering and phishing attacks*. https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks

Greenberg, A. (2020, August 18). *Inside the Twitter hack—and what happened next*. WIRED. https://www.wired.com/story/inside-twitter-hack-election-plan/

Greenberg, A. (2021, May 20). *The full story of the stunning RSA hack can finally be told*. WIRED. https://www.wired.com/story/the-full-story-of-the-stunning-rsa-hack-can-finally-be-told/

National Institute of Standards and Technology. (n.d.). *Phishing*. Computer Security Resource Center Glossary. https://csrc.nist.gov/glossary/term/phishing

National Institute of Standards and Technology. (n.d.). *Social engineering*. Computer Security Resource Center Glossary. https://csrc.nist.gov/glossary/term/social_engineering

SANS Institute. (n.d.). *Glossary of security terms: Social engineering*. https://www.sans.org/security-resources/glossary-of-terms

University of Florida Information Technology. (n.d.). *Quid pro quo*. https://it.ufl.edu/security/learn-security/social-engineering/quid-pro-quo/

Zetter, K. (2006, September 14). *Protect yourself from pretexting*. WIRED. https://www.wired.com/2006/09/protect-yourself-from-pretexting/
