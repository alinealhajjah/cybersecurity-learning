# Incident Report: Network Traffic Analysis (DNS and ICMP)

This activity was completed as part of the Google Cybersecurity Professional Certificate. The scenario is summarized in my own words, and the analysis and conclusions below are my own work. Original course-provided materials are not included.

| | |
|---|---|
| **Course** | Connect and Protect: Networks and Network Security |
| **Type** | Network traffic analysis / incident report |
| **Tools** | tcpdump (network protocol analyzer) |
| **Protocols** | DNS, UDP, ICMP, HTTPS |
| **Skills practiced** | Reading packet captures, troubleshooting network protocols, identifying the cause of an incident, writing an incident report |

---

## 1. Scenario

I work as a cybersecurity analyst at a company that provides IT services to other businesses. Several customers of one client reported that they couldn't open the client's website, `www.yummyrecipesforme.com`. After waiting for the page to load, they got a **"destination port unreachable"** error.

I tried to open the website myself and got the same error. To investigate, I ran **tcpdump** and loaded the page again, so I could capture the traffic and see which network protocol was failing.

**My goal:** analyze the DNS and ICMP traffic, identify which protocol and service were affected, and write a short incident report. Security engineers are handling the fix itself.

---

## 2. Key concepts

- **DNS (Domain Name System):** translates human-readable domain names (like `yummyrecipesforme.com`) into the numeric IP addresses computers use to find websites. DNS servers listen on **port 53**.
- **UDP (User Datagram Protocol):** a fast, connectionless transport protocol. DNS queries are normally sent over UDP.
- **ICMP (Internet Control Message Protocol):** used by network devices to report errors and diagnostic information, such as "port unreachable."
- **HTTPS:** the secure protocol a browser uses to talk to a web server once it knows the server's IP address.
- **A record:** a DNS record that maps a domain name to an IPv4 address. `A?` in a log means "I'm asking for the A record."

**How loading a website normally works:**
1. The browser sends a DNS query over UDP to the DNS server, asking for the website's IP address.
2. The DNS server replies with the IP address.
3. The browser sends an HTTPS request to that IP address and loads the page.

In this incident, the process failed at **step 1**.

---

## 3. Tcpdump log analysis

The key lines from the capture:

```
13:24:32.192571 IP 192.51.100.15.52444 > 203.0.113.2.domain: 35084+ A? yummyrecipesforme.com. (24)
13:24:36.098564 IP 203.0.113.2 > 192.51.100.15: ICMP 203.0.113.2 udp port 53 unreachable length 254
```

| Part of the log | Meaning |
|---|---|
| `13:24:32.192571` | Timestamp: 1:24 p.m. and 32.192571 seconds |
| `192.51.100.15.52444` | Source: my computer's IP address, on port 52444 |
| `>` | Direction of traffic (source > destination) |
| `203.0.113.2.domain` | Destination: the DNS server, on the DNS port (53) |
| `35084` | DNS query ID number |
| `+` | Flags are set on this DNS query |
| `A?` | The query is asking for an A record (the domain's IPv4 address) |
| `(24)` | Size of the query |
| `ICMP ... udp port 53 unreachable` | The DNS server's reply: an ICMP error saying the UDP packet couldn't be delivered to port 53 |

**What happened:**
- **Lines 1–2:** my computer sent a DNS query in a UDP packet to the DNS server, asking for the IP address of `yummyrecipesforme.com`.
- **Lines 3–4:** instead of a DNS answer, the server responded with an **ICMP error**: `udp port 53 unreachable`.
- **Remaining lines:** the query was sent two more times, and each attempt got the same ICMP error.

---

## 4. Incident report

### Part 1: Summary of the problem found in the DNS and ICMP traffic log

After customers reported that they couldn't access `yummyrecipesforme.com`, I used the network protocol analyzer **tcpdump** to investigate. The capture shows that DNS queries sent over **UDP** to the DNS server (`203.0.113.2`) were answered by **ICMP error messages** reading **"udp port 53 unreachable."** Port 53 is the port used by DNS, so the DNS request never reached a working DNS service. The `A?` flag shows the request was trying to get the website's IP address (its A record).

Because the browser never got an IP address, it couldn't send the HTTPS request needed to load the website. **The protocol affected was DNS, and the most likely issue is that the DNS server is not responding on port 53.**

### Part 2: Analysis of the data and possible causes of the incident

**Timeline**
- **1:24 p.m.:** the incident was first observed in the log (`13:24:32`). Several customers reported they couldn't reach the client's website and saw "destination port unreachable."
- The issue was reported to the IT team. I reproduced it by visiting the website myself and got the same error.
- I ran tcpdump and loaded the website again to capture the traffic.

**Findings**
- My computer (`192.51.100.15`) sent a DNS query over UDP to the DNS server (`203.0.113.2`) asking for the website's A record (query ID `35084`).
- About four seconds later (`13:24:36`), the DNS server answered with an ICMP message: **"udp port 53 unreachable."**
- The same query was retried twice more, and each attempt failed the same way.
- This means the UDP packets reached the DNS server's address, but **no service was accepting traffic on port 53**, so the domain couldn't be translated into an IP address.

**Possible causes**
- **DoS / DDoS attack:** the DNS server may have been overwhelmed by malicious traffic, using up its resources so it stopped responding to legitimate requests.
- **Firewall misconfiguration:** a firewall rule, possibly changed by a team member, may be blocking traffic to port 53.
- **DNS service failure:** the DNS service on the server may have crashed or been stopped.

**Next steps**
I reported these findings to my supervisor. The security engineers can confirm the cause by checking whether the DNS service is running, reviewing recent firewall changes, and looking for unusual traffic volume that would point to a DoS attack.

---

## 5. What I learned

- How to read a tcpdump log line by line: timestamp, source and destination, ports, flags, and protocol.
- An error the user sees in the browser ("destination port unreachable") can come from a failure much earlier in the process. Here the website was fine, but DNS failed before the browser ever reached it.
- ICMP is useful for troubleshooting, because it tells you *why* a packet wasn't delivered.
- A good incident report separates **what the data shows** (facts from the log) from **possible causes** (hypotheses to investigate).
