Incident Response Investigation & Tria ge Report

Conduct a full-scale incident investigation and triage analysis focused on the infection vector of Cerber ransomware, using Splunk SIEM data, Suricata alerts, Sysmon logs, HTTP/DNS telemetry, and OSINT to recreate attacker activity, identify indicators of compromise, and produce actionable remediation recommendations.



This analysis was done about a confirmed ransomware incident that affected the workstation-we8105desk and a connected remote file server. You will reconstruct the complete timeline of multi-source SIEM telemetry, map TTPs adversary to MITRE ATT&CK, identify sets of encrypted files, correlate threat intel indicators, and create a complete triage report with IR recommendations.



The identified True Positive Cerber ransomware infection was coming from the malicious domain solidaritedeproximite.org and communicating with the Cerber C2 infrastructure cerberhhyed5frqa.xmfir0.win.


IR Triage Report 

Reconstructed in great detail a 2-hour attack timeline that included VBScript execution, 4,490 characters; payload download: mhtr.jpg, DNS anomalies, and file encryption activity.

Confirmed the effect:

401 encrypted .txt files on local profile

257 encrypted PDFs on the file server at 192.168.250.20

Responsible Parent Process: PID 3968


IR Triage Report 

Key attacker infrastructure and artefacts identified:

Brute-force IP: 23.22.63.114

Malicious executable: 3791.exe

MD5 hash: AAE3F5A29935E6ABCC2C2754D12A9AF0

SHA256: 9709473ab351387aab9e816eff3910b9f28a7a70202e250ed46dba8f820f34a8

Defacement filename: poisonivy-is-coming-for-you-batman.jpeg

CMS targeted: Joomla


Investigation notes

Mapped attacker behavior to MITRE ATT&CK:

T1189 - Drive-by Compromise

T1059.005 Visual Basic Execution

T1105 - Ingress Tool Transfer

T1071.004-DNS C2 Communication

T1486 - Data Encrypted for Impact


IR Triage Report 

Delivered actionable recommendations for containment, response, prevention, and SOC visibility improvements.

Tools & Data Sources

Splunk SIEM

Suricata IDS

Sysmon

Windows Registry Logs

Stream HTTP/DNS

OSINT-domains, hashes, malware indicators



This project demonstrates hands-on capability in:

Ransomware investigation

SIEM alert triage

Timeline reconstruction

Threat Intelligence Correlation

MITRE ATT&CK Mapping

Creating professional IR documentation



Stephen Ettienne
Security+ Certified | Cybersecurity Analyst 
