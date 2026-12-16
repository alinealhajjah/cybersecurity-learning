# Common Network Security Threats

## Introduction

Today's world relies heavily on the internet, whether it's for our daily lives or business. Everything exists and has a digital footprint on the internet. That is why internet security and cybersecurity are important. The excessive use of the internet has made us vulnerable by having our PII or SPII stored in it by organizations. Cyber attacks happen every single day, and it is crucial to learn about them. In order to protect valuable information, we have to study those attacks. Organizations should also carry the responsibility of maintaining a strong security posture in order to ensure business continuity, gain customer trust, and keep a good reputation. Having security controls and safety measures will ensure customer safety and the continuity of a business, and both parties remain happy. There are many types of threats, and all organizations should analyze the threat, protect their systems, and respond effectively.

---

## DoS/DDoS Attacks

**MITRE ATT&CK:** Network Denial of Service (T1498), Endpoint Denial of Service (T1499)

### How It Works

A Denial of Service (DoS) attack is when legitimate users are no longer able to access information, systems, devices, or other networks. This attack works by targeting the availability of resources to users. In a DoS attack, a single system attacks a specific victim. Threat actors flood the network with a huge amount of service requests that are illegitimate or have a fabricated return address. It exhausts the network's bandwidth. As a result of this traffic, the receiver crashes, preventing access to users.

### Examples

#### Smurf Attack

The attacker sends Internet Control Message Protocol (ICMP) broadcast packets to multiple hosts while spoofing the victim's IP address. The hosts respond to the victim, flooding it with traffic and overwhelming its resources.

#### TCP SYN Flood

The method described above works by consuming bandwidth, whereas this attack aims at exhausting the server's memory. Whenever a host attempts to connect to a server, a three-way handshake is established before any actual data transfer occurs. First, the host sends a SYN packet to initiate the handshake. The server then replies with a SYN-ACK packet. Lastly, the host needs to send an ACK packet to establish a successful connection. However, attackers leave the handshake half-open by never sending the final ACK. Each half-open connection is stored in the server's memory, and the server keeps waiting for the host to send the final packet. When thousands of such half-open connections are initiated, the server runs out of memory and crashes. It will not be able to serve legitimate clients, as its memory is filled with forged connection requests.

### DDoS

A Distributed Denial of Service (DDoS) attack is when a threat actor exploits weaknesses or vulnerabilities in many devices to carry out a large-scale attack from multiple systems at once. This works by installing command-and-control software. After taking control of the infected devices, which are now called botnets or zombies, attackers send an escalating amount of service requests or traffic to the victim. To infect the devices, they could use software exploits such as buffer overflows, dangling pointers, code injection, etc. DDoS attacks have a large magnitude because many IoT devices are vulnerable, since they often have weak default passwords, outdated firmware, or limited security controls.

### Real-World Example

One of the most famous attacks happened on February 7, 2000, when Yahoo's servers crashed. Yahoo was unavailable for several hours, which had a big negative impact on its business. Buy.com, eBay and CNN were the other giant companies that were attacked the very next day after Yahoo. Since eBay is an e-commerce marketplace that processes millions of transactions daily, shutting down for several hours caused a huge loss to the company.

Another famous DDoS attack occurred on September 20, 2016, when cybersecurity journalist Brian Krebs was targeted by a massive attack exceeding 620 gigabits per second (Gbps). The attack was carried out using the Mirai botnet, which continuously scanned the internet for vulnerable IoT devices and used them to generate malicious traffic.

### Impact

* Service outages and downtime
* Financial losses due to interrupted operations
* Reputational damage and loss of customer trust
* Reduced productivity and business continuity issues
* Increased operational and recovery costs

### Mitigation Strategies

#### 1. Traffic Filtering and Scrubbing

Organizations can work with Internet Service Providers (ISPs), Content Delivery Networks (CDNs), or specialized DDoS mitigation providers to identify and filter malicious traffic before it reaches the target system.

#### 2. Access Control Lists (ACLs)

Access Control Lists (ACLs) are sets of rules used on network devices such as routers and firewalls to control network traffic. They help block unwanted traffic based on predefined criteria, reducing exposure to attack traffic.

#### 3. Rate Limiting and Load Balancing

Rate limiting restricts the number of requests a user can send within a specific period, while load balancing distributes traffic across multiple servers. Together, these controls help prevent resource exhaustion and improve availability during attacks.

### How an Analyst Would Detect It

* A sudden spike in incoming traffic that is much higher than normal, especially from one IP address (DoS) or from many unfamiliar IP addresses (DDoS).
* In Wireshark or tcpdump, a SYN flood shows a huge number of SYN packets with no final ACK, and the server starts replying with RST, ACK errors or stops responding.
* Users and employees report connection timeout errors, and monitoring tools or the SIEM send alerts about the web server.

> I analyzed a real SYN flood in Wireshark in my lab: [Analyze Network Attacks (SYN Flood)](../../Study-Notes/03-Connect-and-Protect%3Anetworks-and-network-security/Analyze-Network-Attacks-SYN-Flood.md)

---

## Man-in-the-Middle (MitM)

**MITRE ATT&CK:** Adversary-in-the-Middle (T1557)

### How It Works

A man-in-the-middle (MitM) attack targets integrity and confidentiality. The attacker intercepts and alters the data between two entities involved in a communication. This means that the data is no longer authentic and reliable, and an unauthorized hacker can access it.

For example, hackers may alter the victim's Domain Name System (DNS) settings, so when the victim types a web address, they are redirected to harmful locations controlled by the attacker. They could also manipulate the victim's DNS to intercept user credentials.

This attack could work on two or more network devices, and it supports actions like network sniffing, transmitted data manipulation, and exploitation for credential access.

### Real-World Example

Peter Burkholder (2002) analyzed a real-world example of a man-in-the-middle attack against SSL/TLS connections. He described how Dug Song's tool _webmitm_ demonstrated that attackers could transparently intercept encrypted traffic when clients failed to properly validate certificates. The problem was that browsers like Microsoft Internet Explorer would accept any certificate signed by a trusted Certificate Authority, even if it was not issued to the actual server being visited. This allowed an attacker to impersonate a legitimate site, capture sensitive data, and relay traffic without the user realizing.

Burkholder explained that Dug Song demonstrated this by exploiting the weakness: he set up _webmitm_ to act as a proxy, presenting a valid but misleading certificate to the client. Because the browser trusted the certificate, the user's traffic flowed through the attacker's system, giving full visibility and control.

The mitigation technique Burkholder emphasized was strict SSL/TLS client configuration and certificate validation. He argued that users and administrators must enforce proper certificate checking, reject mismatched or suspicious certificates, and educate users not to ignore browser warnings. By ensuring that clients verify the authenticity of certificates, the attack could be prevented, closing the gap that allowed _webmitm_ to succeed.

### Impact

- **Intercept communicated data:** a MitM attacker positions themselves between two communicating parties and can intercept data traveling between them. This allows the attacker to gain unauthorized access to sensitive information.
- **Alter data traveling between communicating parties:** the attacker can modify messages in transit without the knowledge of either party, potentially changing the content or meaning of the communication.
- **Masquerade as one or more entities involved in a communication:** NIST describes MitM as an active wiretapping attack in which the attacker can masquerade as one or more legitimate entities, causing both parties to trust the malicious intermediary.
- **Compromise authentication processes:** in authentication scenarios, the attacker may position themselves between the claimant and verifier, or between a subscriber and a Credential Service Provider (CSP), enabling interception or manipulation of authentication data.

### Mitigation Strategies

- **Mutual authentication:** NIST authentication guidance emphasizes verifying the identities of both communicating parties, reducing the likelihood that an attacker can successfully position themselves between them.
- **Transport Layer Security (TLS):** using TLS provides confidentiality and integrity protection for communications, making it more difficult for attackers to intercept and modify data in transit.
- **Message Authentication Codes (MACs):** NIST defines a MAC as a cryptographic checksum that detects both accidental and intentional modifications of data, providing authenticity and integrity protection.
- **Cryptographic integrity protection:** applying cryptographic mechanisms to verify message integrity helps detect unauthorized modifications made by a MitM attacker.
- **Strong authenticator binding:** NIST recommends secure authenticator binding between subscribers and Credential Service Providers to reduce opportunities for MitM attacks during enrollment and authentication processes.

### How an Analyst Would Detect It

* Certificate warnings or certificate errors in users' browsers, or a certificate that doesn't match the website.
* Duplicate or changing MAC addresses for the same IP address in network logs, which can be a sign of ARP spoofing.
* Connections that should be HTTPS suddenly using HTTP, or traffic passing through an unknown device on the network.

---

## IP Spoofing

### How It Works

IP spoofing is when a threat actor creates IP packets using a false IP address. Attackers manipulate the source address in the packet header so that the victim believes the packet originated from a different system. This allows the attacker to impersonate other computing systems. IP spoofing exploits the fact that the Internet Protocol does not verify whether the source IP address in a packet is authentic. Attackers frequently use IP spoofing in Distributed Denial-of-Service (DDoS) attacks, where spoofed addresses help hide the true origin of the attack and complicate mitigation efforts. It can also support other attacks, including man-in-the-middle attacks and attempts to bypass IP-based trust relationships. This characteristic makes it well suited for large-scale flooding and increasing the magnitude of attacks.

### Real-World Example

On February 28, 2018, GitHub was hit by one of the largest DDoS attacks recorded at that time, reaching 1.35 terabits per second (Tbps). The attackers used IP spoofing together with exposed memcached servers: they sent small requests to these servers with GitHub's IP address as the spoofed source address. The memcached servers then sent much larger responses to GitHub, which amplified the traffic and overwhelmed it. GitHub was unavailable for about 10 minutes until it moved its traffic to a DDoS mitigation service that filtered the malicious traffic. This shows how IP spoofing can be used to make an attack much bigger and hide where it really comes from.

### Impact

This attack has a huge impact, since it supports DDoS attacks and man-in-the-middle attacks. In those two cases, spoofed IP addresses can be used to redirect communications between systems, which enables attackers to manipulate network traffic and disrupt services because of the overwhelming amount of traffic. Another thing is that it negatively impacts confidentiality, integrity and availability.

### Mitigation Strategies

- **Ingress filtering:** routers examine incoming packets and block those with source IP addresses that should not originate from the network they are received from. This prevents forged packets from entering a network.
- **Egress filtering:** network administrators configure routers to make sure that outgoing packets contain source IP addresses belonging only to their own network. This prevents attackers from sending spoofed packets to other networks.
- **Source address validation:** network devices verify that the source IP address of a packet is valid and reachable through the interface it was received on. Packets that fail validation are discarded.

### How an Analyst Would Detect It

* Packets arriving from the internet with source IP addresses that belong to the internal network, or to private IP ranges.
* A large amount of responses arriving that the network never requested, which is a sign of a reflection or amplification attack.
* Source address validation on the firewall logging dropped packets with spoofed addresses.

---

## DNS Poisoning

### How It Works

The Domain Name System (DNS) acts like the internet's phonebook. We remember website names or links like `www.google.com`, and this link is then translated into a machine-friendly IP address like `142.250.190.78`.

DNS caching is when DNS servers store the IP address of a domain so they don't have to look it up again. Cached information stays stored for a limited period called the time to live (TTL), and then it gets removed when the time ends or when someone removes it.

The attack works when the attacker manipulates the DNS server into storing a false IP address instead of the legitimate one. Since the fake information is now stored, here is what will happen:
* The user enters the address of the legitimate site.
* DNS looks up the website in its cache.
* Instead of returning the real IP address, it returns the attacker's IP address.
* The browser connects to the malicious website.

And it will not be removed until the TTL period ends or it is removed manually.

This attack affects accuracy, integrity and availability.

### Real-World Example

Between late February and early April 2005, the SANS Internet Storm Center tracked a widespread DNS poisoning attack. Attackers poisoned vulnerable DNS resolvers, causing users to be redirected from real websites to malicious ones that contained spyware and malware. According to SANS, one affected DNS cache contained 665 poisoned hostnames, meaning users attempting to visit trusted websites, including banking, email, and commercial services, might instead be redirected to attacker-controlled servers without their knowledge. The primary goal of the attackers was to install spyware and generate revenue through malware infections.

### Impact

* Stealing user information like usernames, passwords and financial information
* Installing malware on the victim's device
* Damaging an organization's reputation

### Mitigation Strategies

* **Use DNSSEC:** DNS Security Extensions (DNSSEC) add digital signatures to DNS records, so a DNS resolver can verify that the answer really came from the legitimate source and wasn't changed. This is the main defense against DNS poisoning.
* **Monitor DNS traffic:** continuously monitor DNS logs and network traffic for unusual responses, unexpected IP address changes, or suspicious query patterns that may indicate cache poisoning.
* **Flush the DNS cache after an incident:** if DNS poisoning is suspected, clear the DNS cache on affected clients and DNS servers to remove malicious cached records.
* **Implement firewalls and intrusion detection/prevention systems (IDS/IPS):** firewalls and IDS/IPS solutions can detect and block suspicious DNS traffic or attempts to exploit DNS vulnerabilities.

### How an Analyst Would Detect It

* A well-known domain suddenly resolving to a different IP address than usual in the DNS logs.
* Users reporting that a trusted website looks different, shows certificate warnings, or asks them to download something.
* In tcpdump, DNS responses pointing to an unfamiliar IP address, followed by the browser connecting to it.

> I analyzed DNS traffic in tcpdump in these labs: [Network Traffic Analysis (DNS and ICMP)](../../Study-Notes/03-Connect-and-Protect%3Anetworks-and-network-security/Network-Traffic-Analysis-DNS-ICMP.md) and [Brute Force Attack and Malicious Redirect](../../Study-Notes/03-Connect-and-Protect%3Anetworks-and-network-security/Incident-Report-Brute-Force-Malware-Redirect.md)

---

## Network Attack Comparison

| Attack | Attack Vector | Who Is at Risk | Difficulty to Execute | Ease of Mitigation |
|--------|---------------|----------------|-----------------------|--------------------|
| **DoS / DDoS** | Flooding a target with excessive network traffic from one or multiple compromised systems | Organizations, websites, online services, cloud providers | **Medium–High** (DoS: Medium, DDoS: High due to botnet requirements) | **Medium**: DDoS protection services, traffic filtering, ACLs, rate limiting, and load balancing |
| **Man-in-the-Middle (MitM)** | Intercepting communication between two parties through insecure networks or compromised connections | Users on public Wi-Fi, businesses, online banking users | **Medium** | **Medium–Easy**: TLS/HTTPS, certificate validation, mutual authentication, message integrity checks |
| **IP Spoofing** | Forging the source IP address in network packets to impersonate another system | Organizations, servers, network infrastructure | **Medium** | **Medium**: ingress/egress filtering, source address validation, secure router configuration |
| **DNS Poisoning** | Corrupting DNS cache records to redirect users to malicious websites | Internet users, organizations, DNS servers | **High** | **Medium**: DNSSEC, secure DNS servers, cache management, regular DNS monitoring |

---

## Conclusion

There are many types of attacks, and each one requires specific ways to stop and mitigate it. As we can see, some of them are related to each other and could amplify the problem. For example, IP spoofing is used to make DDoS attacks bigger, and DNS poisoning can be used to carry out a man-in-the-middle attack. Many people and organizations could be at risk, because if there are no frequent security checks, small problems could turn into huge security breaches.

### Key Takeaways

* Most of these attacks can be noticed early in the network traffic, so monitoring logs and setting up alerts is just as important as preventing them.
* Firewalls need to be configured and maintained, because an unconfigured firewall lets attacks like ICMP and SYN floods go straight through.
* Encryption and verification (TLS, certificates, DNSSEC) protect against attacks that try to intercept or redirect traffic.
* Defense in depth is needed: no single control stops all of these attacks, so organizations should layer several of them.

---

## References

Awati, R. (2021, November 5). *What is cache poisoning and how does it work?* TechTarget. https://www.techtarget.com/searchsecurity/definition/cache-poisoning

Burkholder, P. (2002, February 1). *SSL man-in-the-middle attacks*. SANS Institute. https://www.sans.org/white-papers/480/

Cybersecurity and Infrastructure Security Agency. (2021, February 1). *Understanding denial-of-service attacks*. U.S. Department of Homeland Security. https://www.cisa.gov/news-events/news/understanding-denial-service-attacks

GitHub Engineering. (2018, February 28). *DDoS attack incident report*. GitHub Engineering Blog. https://github.blog/news-insights/ddos-incident-report/

Haugsness, K., & SANS Internet Storm Center Incident Handlers. (2005). *DNS cache poisoning detailed analysis report* (Version 2). SANS Internet Storm Center. https://isc.sans.edu/presentations/dnspoisoning.html

MITRE ATT&CK. (2019, April 17). *Network denial of service (T1498)*. MITRE Corporation. https://attack.mitre.org/techniques/T1498/

MITRE ATT&CK. (2025, October 24). *Adversary-in-the-middle (T1557)*. MITRE Corporation. https://attack.mitre.org/techniques/T1557/

National Institute of Standards and Technology. (n.d.). *Man-in-the-middle attack (MitM)*. Computer Security Resource Center. https://csrc.nist.gov/glossary/term/man_in_the_middle_attack

Rao, S. (2011, September 12). *Denial of service attacks and mitigation techniques: Real time implementation with detailed analysis*. SANS Institute. https://www.sans.org/white-papers/33764/
