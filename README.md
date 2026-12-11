# Cloud-Based Security Operations Center (SOC)

### Threat Detection and Incident Response Using Wazuh and AWS

**Author:** Kamma Sathish  
**Project Type:** Hands-on Cybersecurity Portfolio  
**Project Status:** Technical Implementation Completed

## Project Overview

I built a cloud-based Security Operations Center laboratory using AWS EC2 and Wazuh to gain practical experience in security monitoring, threat detection, alert investigation and incident response.

I connected a Windows 11 endpoint to the cloud-hosted Wazuh server, configured security log collection, performed controlled attack simulations, investigated the resulting alerts and verified remediation.

## Project Objectives

- Deploy a cloud-based SIEM environment.
- Configure centralized endpoint security monitoring.
- Collect Windows Security, Sysmon and Microsoft Defender logs.
- Investigate suspicious activities and correlated alerts.
- Understand MITRE ATT&CK techniques.
- Perform incident response and verify remediation.
- Build a centralized SOC monitoring dashboard.

## Tools and Technologies

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu | Server operating system |
| Wazuh | SIEM and security monitoring |
| Filebeat | Security alert forwarding |
| Windows 11 | Monitored endpoint |
| Sysmon | Process and network monitoring |
| Microsoft Defender | Malware detection and remediation |
| PowerShell | Security testing and investigation |
| VirusTotal | File hash reputation analysis |
| MITRE ATT&CK | Threat behavior mapping |

## SOC Architecture

![Cloud SOC Architecture](Architecture/Cloud-SOC-Architecture.png)

Windows Security, Sysmon and Microsoft Defender logs are collected by the Wazuh Agent and transmitted to the AWS-hosted Wazuh Manager.

The manager evaluates incoming events against detection rules. Filebeat forwards generated alerts to the Wazuh Indexer, and the Wazuh Dashboard provides an interface for security monitoring and investigation.

## Detection Scenarios

| Detection Scenario | Event ID | Wazuh Rule | Severity |
|---|---|---|---:|
| Failed Login | 4625 | 60122 | 5 |
| Brute Force Correlation | 4625 / Correlation | 60204 | 10 |
| Encoded PowerShell | Sysmon 1 | 92057 | 12 |
| Scheduled Task Persistence | 4698 | 60228 | 4 |
| Local Account Creation | 4720 | 60109 | 8 |
| Privileged Group Modification | 4732 | 60154 | 12 |
| Malware Detection | 1116 | 62123 | 12 |
| Malware Remediation | 1117 | 62124 | 3 |

## Final SOC Dashboard Results

| Security Metric | Count |
|---|---:|
| Total Security Alerts | 1,024 |
| High-Severity Alerts | 12 |
| Failed Login Alerts | 12 |
| Encoded PowerShell Alerts | 1 |
| Scheduled Task Alerts | 1 |
| Privileged Group Modification Alerts | 2 |
| Malware Detection Alerts | 1 |
| Malware Remediation Events | 2 |

These values represent recorded alerts within the selected monitoring period, not confirmed malicious attacks.

## MITRE ATT&CK Mapping

| Simulated Activity | Relevant Technique |
|---|---|
| Repeated Authentication Failures | T1110 - Brute Force |
| Encoded PowerShell | T1059.001 - PowerShell |
| Scheduled Task Creation | T1053.005 - Scheduled Task |
| Local Account Creation | T1136.001 - Local Account |
| Privileged Group Modification | T1098.007 - Additional Local or Domain Groups |

These mappings describe the observed laboratory behaviors and may differ from built-in Wazuh rule metadata.

## Incident Investigation Workflow

1. Monitor incoming security alerts.
2. Identify potentially suspicious activities.
3. Examine event IDs and detection rules.
4. Review process, account and network information.
5. Correlate endpoint logs with SIEM alerts.
6. Assess the activity and relevant MITRE ATT&CK techniques.
7. Perform appropriate remediation.
8. Verify cleanup and document findings.

## Technical Challenges and Solutions

During the project, I encountered several practical challenges:

- Changes to the AWS public IP address interrupted agent communication.
- Some Windows events were initially unavailable in Wazuh.
- Microsoft Defender logs required additional event channel configuration.

I resolved these issues by updating the agent configuration, restoring connectivity, restarting services and verifying successful log ingestion.

## Project Documentation and Evidence

| Resource | Link |
|---|---|
| Detailed Technical Report | [View Report](Documentation/Cloud-SOC-Lab-Wazuh-AWS-Technical-Final-Report.pdf) |
| Architecture Diagram | [View Architecture](Architecture/) |
| Technical Evidence Screenshots | [View Evidence](Screenshots/) |

The technical report provides detailed implementation steps, detection results, investigation findings and remediation evidence.

## Skills Demonstrated

- Security Information and Event Management (SIEM)
- Cloud Security Monitoring
- Security Alert Triage
- Windows Event Log Analysis
- Endpoint Security Monitoring
- Threat Detection and Investigation
- Log Correlation
- Incident Response and Remediation
- MITRE ATT&CK Mapping
- SOC Dashboard Development
- Technical Troubleshooting
- Technical Documentation

## Project Limitations

This project was implemented in a controlled single-endpoint laboratory environment. It was designed to demonstrate practical SOC workflows rather than production-scale security operations.

Malware detection was tested using the harmless EICAR antivirus test file.

## Conclusion

This project helped me understand how a SOC analyst investigates security alerts, correlates endpoint events and verifies incident remediation. It also strengthened my practical knowledge of SIEM tools, cloud infrastructure, Windows security monitoring and technical troubleshooting.

## Author

Kamma Sathish

Aspiring SOC Analyst | Cybersecurity | Blue Team | SIEM | Threat Detection | Incident Response
