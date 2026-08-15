## Overview

In this project, I analyzed a simulated cybersecurity incident involving an **ICMP Denial-of-Service (DoS) attack** against a company's internal network.

I investigated how the attack occurred, identified the security weakness that allowed it to happen, evaluated the impact on network services, and developed security improvements based on the **NIST Cybersecurity Framework**.

The incident demonstrated how an improperly configured firewall can allow malicious network traffic to overwhelm an organization's resources and interrupt normal business operations.

## Incident Summary

The organization experienced an ICMP flood attack in which a malicious actor sent a large number of ICMP packets into the company's network.

The attack was successful because an **unconfigured firewall** allowed the incoming ICMP traffic to pass through without sufficient restrictions. The large amount of traffic overwhelmed network resources and caused network services to stop responding.

The disruption lasted approximately **two hours**.

### Impact

* Network services became unavailable.
* Normal internal network traffic was disrupted.
* Non-critical services had to be taken offline.
* Critical services had to be restored.
* Business operations were interrupted for approximately two hours.
* The primary security impact was a loss of **availability**.

There was no evidence in the scenario that sensitive data was stolen or modified.

## Incident Response

During the incident, I identified the main response actions taken by the organization:

1. Incoming ICMP traffic was blocked.
2. Non-critical network services were taken offline.
3. Critical network services were restored.
4. The security team investigated the cause of the attack.
5. Additional security controls were implemented after the incident.

The investigation determined that the unconfigured firewall was the main vulnerability that allowed the attack to succeed.

## NIST Cybersecurity Framework Analysis

### Identify

I identified the incident as an **ICMP Denial-of-Service attack**, also known as an ICMP flood or ping flood.

The attacker sent a large volume of ICMP packets to overwhelm network resources and prevent legitimate users from accessing network services.

The main vulnerability was an improperly configured firewall.

The affected environment included:

* Firewall infrastructure
* Network devices
* Internal network resources
* Critical network services
* Non-critical network services

The main security objective affected was **availability**.

## Protect

To improve the organization's security, I identified several protective measures that should be implemented.

I recommended properly configuring and regularly reviewing firewall rules. Incoming ICMP traffic should be restricted and rate-limited so that excessive traffic cannot overwhelm the network.

The organization should also use source IP verification to help identify spoofed addresses and maintain properly configured IDS/IPS controls.

Additional recommendations included:

* Regular firewall configuration reviews
* Vulnerability assessments
* Secure configuration standards
* Network segmentation
* Disabling unnecessary services
* Regular security updates
* Documented firewall change procedures

These controls would reduce the organization's exposure to similar attacks.

## Detect

I identified continuous network monitoring as an important part of detecting future attacks.

The organization should monitor for:

* Unusual ICMP traffic
* Sudden increases in network traffic
* High bandwidth usage
* Traffic from untrusted IP addresses
* Repeated connection attempts
* IDS/IPS alerts
* Firewall security events

I also recommended collecting and reviewing logs from firewalls, IDS/IPS systems, servers, and network devices.

A SIEM could be used to correlate security events from different systems and help identify suspicious activity more quickly.

User activity should also be monitored for unusual login attempts, unexpected privilege changes, unauthorized accounts, and other suspicious behavior.

## Respond

For a future DoS attack, I developed a response process focused on quickly identifying, containing, and controlling the incident.

The response would include:

1. Identify the affected systems.
2. Confirm the type of attack.
3. Block or rate-limit malicious traffic.
4. Use IDS/IPS controls to filter suspicious traffic.
5. Isolate affected systems or network segments when necessary.
6. Disable non-critical services if needed.
7. Protect critical services.
8. Preserve security logs and other evidence.
9. Restore services after the attack has been contained.
10. Document the incident and conduct a lessons-learned review.

Important evidence would include firewall logs, IDS/IPS alerts, network traffic information, timestamps, source and destination IP addresses, and bandwidth statistics.

## Recover

For recovery, I identified the need for reliable backups and documented recovery procedures.

The organization should maintain current copies of:

* Firewall configurations
* Network diagrams
* System inventories
* Incident-response procedures
* Critical-service information
* Backup configurations

Critical services should be restored first and tested before non-critical services are brought back online.

During recovery, network traffic should continue to be monitored to ensure that the attack has stopped and does not resume.

After recovery, the organization should document lessons learned and update its security and recovery procedures.

## Security Improvements Implemented

Following the incident, the organization implemented several important security controls:

* **ICMP rate limiting** on the firewall
* **Source IP verification** to help identify spoofed traffic
* **Network monitoring** to identify abnormal traffic patterns
* **IDS/IPS filtering** to detect and block suspicious ICMP traffic

These controls provide multiple layers of protection against future network-based attacks.

## Skills Demonstrated

Through this project, I demonstrated knowledge of:

* Network security
* Denial-of-Service attacks
* ICMP traffic
* Firewall configuration
* IDS/IPS
* Network monitoring
* Incident response
* Incident recovery
* Vulnerability identification
* Risk mitigation
* NIST Cybersecurity Framework

## Key Takeaways

This project helped me understand how a firewall misconfiguration can create a significant security vulnerability.

I also learned that effective cybersecurity requires multiple layers of protection. Preventive controls alone are not enough. Organizations need the ability to **identify, protect, detect, respond, and recover** from security incidents.

Using the NIST Cybersecurity Framework allowed me to approach the incident from both a technical and organizational perspective and develop a more complete network security strategy.
