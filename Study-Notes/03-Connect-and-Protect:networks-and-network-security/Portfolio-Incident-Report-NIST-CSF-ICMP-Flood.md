# Portfolio Activity: Incident Report Analysis Using the NIST CSF (ICMP Flood)

This activity was completed as part of the Google Cybersecurity Professional Certificate. The scenario is summarized in my own words, and the analysis and plan below are my own work. Original course-provided materials are not included.

| | |
|---|---|
| **Course** | Connect and Protect: Networks and Network Security |
| **Type** | Portfolio activity: incident report analysis |
| **Framework** | NIST Cybersecurity Framework (CSF): Identify, Protect, Detect, Respond, Recover |
| **Attack** | DoS (ICMP flood) |
| **Skills practiced** | Incident analysis, applying the NIST CSF, security planning |

---

## 1. Scenario

I work as a cybersecurity analyst for a multimedia company that offers web design, graphic design and social media marketing to small businesses. The company was hit by a **DoS attack**: a flood of ICMP packets made the network services stop responding, and normal internal traffic couldn't reach any network resources for **two hours**.

The incident team blocked incoming ICMP packets, took non-critical network services offline and restored the critical ones. The investigation found that the attacker sent the ICMP flood through an **unconfigured firewall**. The network security team then added:
- a firewall rule to limit the rate of incoming ICMP packets
- source IP address verification on the firewall, to catch spoofed IP addresses
- network monitoring software to detect abnormal traffic patterns
- an IDS/IPS to filter suspicious ICMP traffic

My task is to analyze the incident and create a plan to improve the company's network security using the five functions of the NIST CSF.

---

## 2. My analysis notes

### Assessing the situation
- DoS attack because of an unconfigured firewall
- The network went down for 2 hours
- Flood of ICMP packets

The network security team has implemented:
- A new firewall rule to limit the rate of incoming ICMP packets
- Source IP address verification on the firewall to check for spoofed IP addresses on incoming ICMP packets
- Network monitoring software to detect abnormal traffic patterns
- An IDS/IPS system to filter out some ICMP traffic based on suspicious characteristics

### Main goal
To create a plan to improve my company's network security, following the NIST CSF.

### Definitions
- **Internet Control Message Protocol (ICMP):** a protocol used by devices to tell each other about data transmission errors across the network, to troubleshoot quickly.
- **IP spoofing:** an attacker impersonating an authorized system to gain network access, bypassing firewall rules. They pretend to be a legitimate user to communicate with a target computer.
  - To protect against IP spoofing: encryption, firewall configuration.
- **Intrusion detection system (IDS):** an application that monitors system activity and alerts on possible intrusions. It alerts administrators based on the signature of malicious traffic, and only reports an intrusion to the admin.
- **Intrusion prevention system (IPS):** an application that monitors system activity for intrusive activity and takes action to stop the activity. It offers even more protection than an IDS, because it actively stops anomalies when they are detected.

---

## 3. Incident report analysis

### Summary of the incident
Recently, the company experienced a security breach that put down the systems for 2 hours. The security analyst team discovered that it was a DoS attack. After investigation, it turns out that a threat actor had sent a flood of ICMP packets that consumed the organization's bandwidth, and this happened because of an undiscovered vulnerability: they found an unconfigured firewall. The team responded by blocking the attack and stopping all non-critical network services.

### Identify
An **ICMP flood attack** is a type of DoS attack where the hacker floods the network bandwidth with ICMP packets until the server crashes and stops responding.

### Protect
The cybersecurity team implemented a strategy:
1. A new firewall rule to limit the rate of incoming ICMP packets.
2. Source IP address verification on the firewall to check for spoofed IP addresses on incoming ICMP packets.
3. Network monitoring software to detect abnormal traffic patterns.
4. An IDS/IPS system to filter out some ICMP traffic based on suspicious characteristics.

### Detect
The detection method is to configure source IP address verification on the firewall to check for spoofed IP addresses on the incoming traffic, with an IPS/IDS system to alert and take action.

### Respond
For future incidents, the team should first contain the attack by isolating the affected systems and blocking the incoming ICMP traffic, so the rest of the network can keep working. Then the non-critical network services should be taken offline, so the critical ones are not affected.

After that, we should analyze the network logs to find out where the attack came from and how it got through, so we can understand the incident. Lastly, we should update the firewall rules and our response procedures based on what we learned, and communicate it to the IT staff and the employees affected, so everyone knows what happened and what to do next time.

### Recover
To recover from an ICMP flood attack, the network services need to be restored to normal. The critical network services should be restored first, and once the flood has stopped, the non-critical services can be brought back online.

Another thing is to have backups and a clear recovery plan, so the team knows which systems to restore first and the network can come back faster. This helps the company return to normal operation quickly and reduce downtime next time.

---

## 4. What I learned

_To add._
