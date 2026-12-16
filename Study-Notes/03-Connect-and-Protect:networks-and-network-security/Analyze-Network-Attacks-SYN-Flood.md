# Incident Report: Analyze Network Attacks (SYN Flood)

This activity was completed as part of the Google Cybersecurity Professional Certificate. The scenario is summarized in my own words, and the analysis and conclusions below are my own work. Original course-provided materials are not included.

| | |
|---|---|
| **Course** | Connect and Protect: Networks and Network Security |
| **Type** | Network attack analysis / incident report |
| **Tools** | Wireshark (packet sniffer) |
| **Protocols** | TCP, HTTP |
| **Skills practiced** | Reading a Wireshark log, identifying a network attack, explaining its impact |

---

## 1. Scenario

I work as a security analyst for a travel agency that advertises deals on its website. Employees use the sales page every day to find vacation packages for customers.

One afternoon, the monitoring system sent an alert about a problem with the web server. When I tried to open the website, I got a **connection timeout** error. I captured the traffic with a packet sniffer and saw a huge number of **TCP SYN requests** coming from an unfamiliar IP address. The server was overwhelmed and could no longer respond.

To contain it, I took the server offline so it could recover and blocked the attacker's IP address on the firewall. That is only a temporary fix, because an attacker can spoof other IP addresses. My task is to identify the attack and explain to my manager how it affected the server and the employees.

---

## 2. My analysis notes

### Assessing the situation
- A problem with the web server
- Connection timeout error message
- A large number of TCP SYN requests from an unfamiliar IP address
- Overwhelming traffic

### IP addresses in the log
| IP address | Who |
|---|---|
| `192.0.2.1` | The company's web server |
| `198.51.100.x` | Employees' computers |
| `203.0.113.0` | The attacker |

### Protocols used
- **TCP**, at the transport layer of the TCP/IP model. Once the connection to the web server is established, the traffic changes to **HTTP**.
- Source port → destination port: `42584 → 443`

### Wireshark log analysis
- The attack starts at **log number 52**. At first it looked like a normal request, but the same source kept sending more and more SYN requests, which is abnormal. We know this is the attacker because the same source IP repeats.
- **Numbers 73, 77, 80, 85, 92 and 121** are normal TCP connections from employees that failed because of the overflowing traffic, starting at number 73.
- Starting from **number 81**, normal TCP handshakes stopped working.
- By **number 123**, the server stopped responding.
- **Errors:**
  - `RST, ACK` at numbers 73, 80, 83, 85, 89, 92, 95, 100, 103, 105, 117, 121 and 124
  - `HTTP/1.1 504` (Gateway Timeout) at number 77

---

## 3. Incident report

### Section 1: Identify the type of attack that caused this network interruption

One potential explanation for the website's connection timeout error message is a **DoS attack**. It makes sense because a DoS attack stops systems from performing legitimate activity or responding to legitimate traffic. After using a packet sniffer to identify the issue, the logs showed that an unfamiliar IP address, `203.0.113.0`, was sending a huge number of TCP SYN requests. This caused overwhelming traffic that made the web server stop responding and give the "timeout" error message.

Starting from log number 81, normal TCP handshakes stopped working. Also, numbers 73, 77, 80, 85, 92 and 121 failed to connect because of the overwhelming traffic. By number 123, the server stopped responding. This event must be a network-level DoS attack, a **TCP SYN flood attack** to be exact.

### Section 2: Explain how the attack is causing the website to malfunction

When website visitors try to establish a connection with the web server, a **three-way handshake** occurs using the TCP protocol:

1. **SYN:** the initial request from a visitor to connect with the web server.
2. **SYN, ACK:** the web server's response, agreeing to the connection.
3. **ACK:** the visitor's machine acknowledging the permission to connect.

Those are the steps for a successful TCP connection.

This connection fails when an attacker sends a large number of SYN packets. Each request takes up some of the server's resources while it waits for the handshake to finish, so the requests exceed what the server can handle, and it crashes and stops responding. We can already see this in the logs. For example, there were 13 `RST, ACK` errors, which means the connection attempt was dropped, and 6 employee connections failed because of the overflowing traffic. Lastly, the web server stopped responding.

The logs indicate that the web server became overwhelmed and was unable to process visitors' SYN requests, starting from log number 81. The server is unable to open new connections for new visitors, who receive a connection timeout message. Starting from log number 123, it stopped responding completely.

**Consequences for the organization:** since this is a network-level DoS attack (a SYN flood), the server became overwhelmed and crashed. I already took the server offline temporarily so the machine could recover. The attack is very damaging to the organization, because it causes a service outage and downtime, and financial losses from interrupted operations. Employees can't reach the sales page to find vacation packages for customers.

---

## 4. What I learned

_To add._
