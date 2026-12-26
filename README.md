# SOC Analyst Portfolio

Incident tickets, Splunk queries and analysis notes showing how I approach alert triage and investigation as a SOC / Blue Team analyst.

> **Note:** All scenarios are fictional. This repository contains no real organisational, customer or confidential data.

## Start here

| Scenario | What it covers | MITRE ATT&CK |
|---|---|---|
| Impossible travel sign-in | Suspected credential compromise | T1078 Valid Accounts |
| Password spray | Spray attempt against an external VPN portal | T1110.003 Password Spraying |
| Phishing email | Credential harvesting link | T1566.002 Spearphishing Link |
| Malware dropper | Obfuscated PowerShell command | T1059.001 PowerShell |
| SMB enumeration | Suspected lateral movement | T1135 Network Share Discovery |

## Splunk queries

| File | Focus |
|---|---|
| Authentication | Impossible travel, password spraying |
| Malware and EDR | Suspicious PowerShell and malware execution |
| Lateral movement | SMB enumeration and lateral movement |

## Skills demonstrated

- **Alert triage:** interpreting SIEM and EDR alerts and deciding what needs action
- **Investigation:** analysing authentication anomalies, suspicious processes and phishing
- **Detection logic:** writing searches with aggregation and correlation across log sources
- **Response:** recommending containment and remediation steps
- **Documentation:** recording evidence and decisions clearly

The tickets are modelled on workflows involving Splunk, Microsoft Sentinel, Microsoft Defender and CrowdStrike Falcon, and on standard incident response processes.

## Repository structure

```text
soc-analyst-portfolio/
├── tickets/          # Incident reports
├── splunk-queries/   # Detection and hunting queries
└── README.md
```

## Roadmap

- [ ] New scenarios: early-stage ransomware, AWS/Azure alerts, privilege escalation, DNS tunnelling
- [ ] More Splunk and Sentinel queries
- [ ] Sigma rules and threat hunting playbooks
- [ ] Full MITRE ATT&CK mapping inside each ticket
- [ ] Sample log datasets
- [ ] Investigation workflow diagrams

## Contact

**Chayan Panchal**

- LinkedIn: [linkedin.com/in/chayan-panchal-977108243](https://www.linkedin.com/in/chayan-panchal-977108243/)
- GitHub: [github.com/ChayanPanchal](https://github.com/ChayanPanchal)

Recruiters and hiring teams are welcome to get in touch.
