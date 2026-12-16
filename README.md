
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

```xml
<rule id="100100" level="13">
  <if_sid>92057</if_sid>
  <description>SOC LAB: Custom alert - encoded PowerShell command detected.</description>
  <mitre>
    <id>T1059.001</id>
  </mitre>
  <group>sysmon,powershell,encoded_command,</group>
</rule>
```

## Testing and Validation

Executed a controlled PowerShell test on the Windows 11 endpoint using Base64 encoding.

```powershell
$command = "Write-Output 'SOC LAB CUSTOM RULE TEST'"
$encoded = [Convert]::ToBase64String(
    [Text.Encoding]::Unicode.GetBytes($command)
)
powershell.exe -NoProfile -EncodedCommand $encoded
```

### Detection Results

- Confirmed Sysmon Event ID 1 process creation logging.
- Verified Wazuh built-in rule 92057 detected encoded PowerShell execution.
- Developed custom detection rule 100100.
- Successfully validated the Wazuh configuration.
- Restarted the Wazuh manager.
- Confirmed custom alert 100100 appeared in the Wazuh dashboard.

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

Successfully implemented and tested a custom Wazuh detection rule for encoded PowerShell execution.

This project demonstrates practical experience with endpoint security monitoring, SIEM detection development, and security alert investigation.

**Note:** Encoded PowerShell is not inherently malicious. Alerts require investigation and contextual analysis.
