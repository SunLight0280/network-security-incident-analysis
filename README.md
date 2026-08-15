# Network Security Incident Analysis: ICMP DoS Attack

## Project Overview

In this project, I analyzed a cybersecurity incident involving an **ICMP Denial-of-Service (DoS) attack** against a multimedia company. I used the NIST Cybersecurity Framework to evaluate the incident, identify security weaknesses, and develop recommendations for improving the organization's network security.

The attack caused network services to become unavailable for approximately **two hours**. The incident helped me understand how network misconfigurations can create vulnerabilities and how security teams can use monitoring, prevention, incident response, and recovery procedures to reduce the impact of future attacks.

---

## Incident Summary

The company experienced an ICMP flood attack in which a malicious actor sent a large volume of ICMP packets into the organization's network.

The attack was successful because an **unconfigured firewall** allowed the incoming ICMP traffic to pass through without sufficient restrictions. The large amount of traffic overwhelmed network resources and prevented normal internal network traffic from accessing network services.

### Impact

* Network services became unavailable.
* Normal internal network traffic was disrupted.
* Non-critical services had to be taken offline.
* Critical services had to be restored.
* The disruption lasted approximately two hours.
* The primary security impact was a loss of **availability**.
* There was no evidence provided that data was stolen or modified.

### Initial Response

The incident management team responded by:

1. Blocking incoming ICMP traffic.
2. Taking non-critical network services offline.
3. Restoring critical network services.
4. Investigating the source and cause of the attack.

After the investigation, the security team implemented additional protections, including ICMP rate limiting, source IP verification, network monitoring, and IDS/IPS filtering.

---

# NIST Cybersecurity Framework Analysis

## Identify

I identified the incident as a **Denial-of-Service attack**, specifically an **ICMP flood attack**.

The attacker attempted to overwhelm our network by sending a large number of ICMP packets. The main vulnerability was an **unconfigured firewall** that did not properly restrict incoming ICMP traffic.

The affected systems included the firewall, network infrastructure, and network services that depended on the affected network resources.

The attack came from an external malicious actor. Because attackers can spoof IP addresses, the source IP addresses observed during the attack may not have represented the attacker's actual location.

The biggest impact was to the **availability** of our network services. The incident lasted about two hours and interrupted normal business operations.

---

## Protect

To prevent a similar attack, I would make sure all firewalls are properly configured and regularly reviewed.

I would use firewall rules to limit unnecessary incoming traffic and apply **ICMP rate limiting** to prevent excessive ICMP packets from overwhelming the network.

I would also use source IP verification to help identify spoofed traffic and make sure the IDS/IPS is properly configured to detect and block suspicious traffic.

Additional improvements I would recommend include:

* Regular firewall configuration reviews
* Vulnerability assessments
* Secure network-device configurations
* Network segmentation
* Regular security updates
* Disabling unnecessary services and ports
* Documented firewall change-management procedures

These controls would reduce the chance of another misconfiguration being exploited.

---

## Detect

I would continuously monitor network traffic for abnormal activity. Examples would include sudden increases in ICMP traffic, unusual bandwidth usage, or traffic coming from untrusted external IP addresses.

I would use network monitoring tools, firewall logs, and IDS/IPS alerts to identify suspicious activity.

I would also establish normal network traffic baselines. This would make it easier to recognize when traffic suddenly deviates from normal behavior.

For user activity, I would monitor:

* Successful and failed login attempts
* Unusual login locations
* Unexpected privilege changes
* Unauthorized accounts
* Suspicious account activity
* Unusual access to network resources

A SIEM solution could also be used to collect and correlate logs from multiple security devices. This would help the security team identify potential threats faster.

---

## Respond

If another DoS attack occurred, my first step would be to determine which systems are affected and confirm the source and type of malicious traffic.

I would then work with the security team to contain the attack by:

1. Blocking or rate-limiting malicious traffic.
2. Using the IDS/IPS to filter suspicious traffic.
3. Isolating affected network segments if necessary.
4. Temporarily disabling non-critical services.
5. Protecting critical services and resources.

I would preserve important evidence such as firewall logs, IDS/IPS alerts, network traffic information, timestamps, source and destination IP addresses, and bandwidth statistics.

After containing the attack, I would verify that the malicious traffic had stopped before restoring services.

I would also document the incident and conduct a **lessons-learned review** to determine what worked, what did not work, and what security controls should be improved.

---

## Recover

For recovery, I would make sure that the organization has current backups of important firewall and system configurations.

I would also maintain updated:

* Network diagrams
* System inventories
* Firewall configurations
* Incident-response procedures
* Contact information
* Critical-service lists
* Backup and recovery procedures

I would restore **critical network services first** and verify that they are operating correctly. After that, I would restore non-critical services.

Before returning systems to normal operation, I would verify that the firewall and other security controls are properly configured and that the attack has been completely contained.

During the recovery process, I would continue monitoring network traffic for signs of another attack.

After recovery, I would document lessons learned and update the organization's security and recovery procedures. I would also recommend regularly testing the recovery plan so the team is prepared for future cybersecurity incidents.

---

## Key Takeaways

This incident showed me how a simple **firewall misconfiguration** can create a significant security risk. It also demonstrated why cybersecurity requires more than just preventing attacks.

A strong security strategy needs to:

* **Identify** vulnerabilities and understand potential threats.
* **Protect** systems with appropriate security controls.
* **Detect** abnormal activity as quickly as possible.
* **Respond** effectively when an incident occurs.
* **Recover** critical operations and improve security after the incident.

This analysis helped me apply the NIST Cybersecurity Framework to a realistic network security incident and understand how security controls work together throughout the incident lifecycle.

## Skills Demonstrated

* Incident analysis
* Network security
* DoS/ICMP flood analysis
* Firewall security
* IDS/IPS concepts
* Network traffic monitoring
* Incident response
* Disaster recovery
* Risk assessment
* NIST Cybersecurity Framework
* Security documentation
