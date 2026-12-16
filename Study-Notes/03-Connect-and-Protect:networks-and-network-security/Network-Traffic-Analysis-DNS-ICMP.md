# Incident Report: Network Traffic Analysis (DNS and ICMP)

This activity was completed as part of the Google Cybersecurity Professional Certificate. The scenario is summarized in my own words, and the analysis and conclusions below are my own work. Original course-provided materials are not included.

| | |
|---|---|
| **Course** | Connect and Protect: Networks and Network Security |
| **Type** | Network traffic analysis / incident report |
| **Tools** | tcpdump (network protocol analyzer) |
| **Protocols** | DNS, UDP, ICMP, HTTPS |
| **Skills practiced** | Reading a tcpdump log, identifying the affected protocol, writing an incident report |

---

## 1. Scenario

I work as a cybersecurity analyst at a company that provides IT services to other businesses. Several customers of one client reported that they couldn't open the client's website, `www.yummyrecipesforme.com`, and got a **"destination port unreachable"** error after waiting for the page to load.

I tried to visit the website and got the same error. To troubleshoot, I ran **tcpdump** and loaded the page again to capture the traffic. My task is to find which network protocol and service were affected and write an incident report. Security engineers are handling the fix.

---

## 2. My analysis notes

**Goal:** analyze DNS and ICMP traffic in transit, and identify which network protocol was affected.

### Assessing the situation
- Customers are not able to access the client company's website, and they get the error "destination port unreachable".
- After using tcpdump, we found ICMP packets containing the error message "udp port 53 unreachable".

### Definitions and protocols
- **DNS:** translates human-readable domain names into numerical IP addresses that computers use to locate websites.
- **UDP:** a communication protocol. It sends DNS requests to local DNS servers in the TCP/IP model (it gets them to their destination).
- **HTTPS:** provides a method of communication between clients and website servers, for secure web access.

### Tcpdump log analysis

```
13:24:32.192571 IP 192.51.100.15.52444 > 203.0.113.2.domain: 35084+ A? yummyrecipesforme.com. (24)
13:24:36.098564 IP 203.0.113.2 > 192.51.100.15: ICMP 203.0.113.2 udp port 53 unreachable length 254
```

- `13:24:32.192571` is the timestamp.
- This request is sent in a UDP packet. It shows the outgoing request from my computer to the DNS server, requesting the IP address.
- The 3rd and 4th lines are the response to the UDP packet. `ICMP 203.0.113.2` is the start of the error message: the UDP packet is undeliverable to port 53 of the DNS server.

---

## 3. Incident report

### Section 1: Provide a summary of the problem found in the DNS and ICMP traffic log

After finding an error while trying to access yummyrecipesforme.com, we used a network analyzer tool, tcpdump, to identify the problem. The results of the network analysis show that the ICMP response returned the error message "udp port 53 unreachable". Port 53 is associated with the DNS server, which shows a problem with the DNS performance. Another thing is that there was an "A?" flag associated with the UDP message, which shows it was a DNS request for the website's IP address. This indicates a DNS operation error. Most likely, the issue is that the DNS server is unresponsive.

### Section 2: Explain your analysis of the data and provide at least one cause of the incident

The problem was reported when a number of customers were unable to access the company's website, yummyrecipesforme.com, and it was reported to the IT department. After that, we tried to open the website in the browser, and it gave the error "destination port unreachable". So we used a network analyzer tool, tcpdump, to identify the issue.

The tcpdump log analysis showed the UDP packet going from my computer to the DNS server to retrieve the IP address of the website:

`13:24:32.192571 IP 192.51.100.15.52444 > 203.0.113.2.domain: 35084+ A?`

After this request, the response was:

`13:24:36.098564 IP 203.0.113.2 > 192.51.100.15: ICMP 203.0.113.2 udp port 53 unreachable length 254`

`ICMP 203.0.113.2` is the start of the error message. In the request, we see that there was a "+" sign next to the query identification number, which indicates that there was a flag associated with the UDP message. The "A?" indicates a flag associated with the DNS request for an A record, which maps the domain name to the IP address.

After analyzing and identifying the issues, we can tell that there is a problem with the DNS performance: it is not responding. This makes the cause of the incident likely to be a **DoS/DDoS attack**, where the attacker consumed and exhausted the server, or a **misconfiguration of a firewall** by a team member.

---

## 4. What I learned

_To add._
