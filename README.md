
# Wazuh Custom Detection Engineering: Encoded PowerShell Execution

## Project Overview

Developed and deployed a custom Wazuh detection rule to identify encoded PowerShell execution on a Windows 11 endpoint.

This project demonstrates hands-on experience with SIEM monitoring, endpoint telemetry, custom detection engineering, and MITRE ATT&CK mapping.

## Technologies Used

- Wazuh SIEM 4.14
- Sysmon
- Windows 11
- Ubuntu Server
- PowerShell
- MITRE ATT&CK

## Detection Details

| Attribute | Value |
|---|---|
| Detection | Encoded PowerShell Execution |
| Custom Rule ID | 100100 |
| Alert Level | 13 |
| Parent Rule | 92057 |
| MITRE Technique | T1059.001 |
| Data Source | Sysmon Event ID 1 |

## Custom Wazuh Detection Rule

Created a custom rule that uses Wazuh's built-in encoded PowerShell detection as its parent rule.

<img width="376" height="79" alt="image" src="https://github.com/user-attachments/assets/af1a5f45-5fa9-4e05-bc39-fa0d4dc5c111" />


## Testing and Validation

Executed a controlled PowerShell test on the Windows 11 endpoint using Base64 encoding.

<img width="500" height="83" alt="image" src="https://github.com/user-attachments/assets/5afb10e5-17d6-4b4f-ad59-4a18666de7a5" />


### Detection Results

- Confirmed Sysmon Event ID 1 process creation logging.
- Verified Wazuh built-in rule 92057 detected encoded PowerShell execution.
- Developed custom detection rule 100100.
- Successfully validated the Wazuh configuration.
- Restarted the Wazuh manager.
- Confirmed custom alert 100100 appeared in the Wazuh dashboard.

<img width="871" height="398" alt="image" src="https://github.com/user-attachments/assets/da6f4f3e-cb8a-40f6-97e1-e0076715620f" />

<img width="460" height="394" alt="image" src="https://github.com/user-attachments/assets/5604267f-0313-4b64-b126-98c716b20462" />


## SOC Investigation Workflow

When this alert triggers, an analyst should:

1. Identify the affected endpoint and user.
2. Examine the PowerShell command-line arguments.
3. Investigate the parent process.
4. Review related Sysmon events.
5. Decode and inspect the command in a controlled environment.
6. Determine whether the activity is authorized or suspicious.
7. Document findings and escalate if necessary.

## MITRE ATT&CK Mapping

**Tactic:** Execution  
**Technique:** PowerShell  
**Technique ID:** T1059.001

Reference: https://attack.mitre.org/techniques/T1059/001/

## Skills Demonstrated

- SIEM monitoring and alert analysis
- Custom Wazuh detection engineering
- Windows endpoint monitoring
- Sysmon event analysis
- PowerShell security monitoring
- MITRE ATT&CK mapping
- Security event correlation
- SOC alert triage

## Project Outcome

Successfully developed and tested a custom Wazuh detection rule to identify suspicious PowerShell activity involving encoded commands on a monitored Windows 11 endpoint.

This project demonstrates hands-on experience with SIEM detection engineering, Windows event monitoring, custom rule development, and security event investigation.

### Key Achievements

- **Custom Detection Engineering:** Developed a custom Wazuh detection rule (Rule ID: `100100`) to identify encoded PowerShell execution.
- **MITRE ATT&CK Mapping:** Mapped the detection to `T1059.001 – Command and Scripting Interpreter: PowerShell`.
- **Detection Testing:** Generated controlled PowerShell activity using the `-EncodedCommand` parameter to simulate suspicious execution.
- **Alert Validation:** Confirmed that Wazuh successfully detected the simulated activity and generated a custom security alert.
- **SIEM Investigation:** Reviewed generated alerts in the Wazuh dashboard and validated detection results.

### Skills Demonstrated

- Wazuh SIEM configuration and custom rule development
- SIEM detection engineering
- Windows endpoint monitoring
- PowerShell security analysis
- MITRE ATT&CK framework
- Security event investigation
- Alert validation and triage

### Final Takeaway

This project provided practical experience developing and validating custom SIEM detection rules to identify suspicious endpoint activity. It strengthened my understanding of how SOC analysts investigate potentially malicious behavior, develop detection logic, and turn security events into actionable alerts.
