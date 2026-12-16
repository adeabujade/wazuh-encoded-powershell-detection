Custom Detection Engineering: Encoded PowerShell Execution

Project Overview

Developed and deployed a custom detection rule in Wazuh to identify PowerShell processes executing Base64-encoded commands. This project demonstrates hands-on experience with SIEM monitoring, Windows endpoint telemetry, detection engineering, and MITRE ATT&CK mapping.

The custom rule builds on Wazuh's native detection capabilities to generate a dedicated alert for encoded PowerShell execution, providing an additional detection point for SOC monitoring and investigation.

Technology Stack

SIEM: Wazuh 4.14

Endpoint Monitoring: Sysmon

Endpoint OS: Windows 11

Server OS: Ubuntu Server

Scripting: PowerShell

Detection Framework: MITRE ATT&CK

Detection Engineering

Detection Name: Encoded PowerShell Execution
Custom Rule ID: 100100
Alert Severity: Level 13
Parent Detection: Wazuh Rule 92057
MITRE ATT&CK: T1059.001 – PowerShell

Custom Wazuh Rule

The following custom rule generates a dedicated alert when Wazuh's built-in encoded PowerShell detection is triggered.

<rule id="100100" level="13">
  <if_sid>92057</if_sid>
  <description>SOC LAB: Custom alert - encoded PowerShell command detected.</description>
  <mitre>
    <id>T1059.001</id>
  </mitre>
  <group>sysmon,powershell,encoded_command,</group>
</rule>

Testing & Validation

Conducted controlled testing on a Windows 11 endpoint to verify that encoded PowerShell execution was detected and forwarded to Wazuh.

Test Command

$command = "Write-Output 'SOC LAB CUSTOM RULE TEST'"
$encoded = [Convert]::ToBase64String(
    [Text.Encoding]::Unicode.GetBytes($command)
)
powershell.exe -NoProfile -EncodedCommand $encoded

Results

Successfully collected Sysmon Event ID 1 process creation events.

Confirmed Wazuh's built-in rule 92057 detected the encoded PowerShell execution.

Implemented custom rule 100100 using parent-rule correlation.

Validated the custom rule configuration.

Successfully generated and verified the custom alert in the Wazuh dashboard.

SOC Analyst Investigation Process

When an encoded PowerShell alert is generated, the following investigation steps can help determine whether the activity is legitimate or potentially malicious:

Investigation Step

Analyst Action

Endpoint Identification

Identify the affected Windows endpoint and logged-in user.

Process Analysis

Review the PowerShell executable and command-line arguments.

Parent Process Analysis

Identify the process responsible for launching PowerShell.

Event Correlation

Review surrounding Sysmon events for related activity.

Command Analysis

Decode and inspect the Base64 command in a controlled environment.

Incident Assessment

Determine whether the activity is authorized or suspicious.

Documentation

Record findings and escalate when necessary.

MITRE ATT&CK Mapping

Tactic

Technique

Technique ID

Execution

PowerShell

T1059.001

Skills Demonstrated

SIEM monitoring and alert analysis

Custom Wazuh detection rule development

Windows endpoint monitoring

Sysmon event collection and analysis

PowerShell security monitoring

MITRE ATT&CK framework mapping

Security event correlation

SOC alert triage and investigation

Project Outcome

Successfully developed and tested a custom Wazuh detection rule for encoded PowerShell execution. This project strengthened practical experience in identifying suspicious endpoint activity, developing SIEM detections, and applying structured SOC investigation techniques.

Note: This is a controlled home lab demonstration. Encoded PowerShell is not inherently malicious; alerts require contextual investigation.
