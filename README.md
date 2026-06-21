Ka SIEM Brute Force Detection Lab

Overview
This lab demonstrates real-world SOC analyst skills by deploying 
Wazuh SIEM, creating custom AI-generated detection rules, and 
simulating a brute force attack to validate detection capabilities.

Tools Used
- Wazuh SIEM (Docker deployment)
- Hydra (brute force simulation)
- Kali Linux
- MITRE ATT&CK Framework

What I Did
1. Deployed Wazuh SIEM using Docker on Kali Linux
2. Configured system memory limits for stable operation
3. Deployed Wazuh agent on Kali Linux endpoint
4. Used AI to generate custom XML brute force detection rule
5. Rule triggers Level 10 Critical alert after 5 failed SSH 
   logins within 60 seconds from same IP
6. Simulated brute force attack using Hydra wordlist
7. Monitored real-time alerts on Wazuh dashboard
8. Analyzed MITRE ATT&CK T1110.001 technique detection

Detection Rule Created
- Rule ID: 100001
- Level: 10 (Critical)
- Trigger: 5 failed SSH logins within 60 seconds
- MITRE Technique: T1110.001 (Brute Force: Password Guessing)

Results
- 21 authentication failures detected
- 120 total security events generated
- MITRE ATT&CK Credential Access tactics identified
- Threat Hunting dashboard populated with attack timeline

Screenshots
See screenshots folder for evidence of:
- Agent deployment and active status
- Custom rule in local_rules.xml
- Hydra brute force attack execution
- Wazuh Threat Hunting dashboard alerts
- MITRE ATT&CK event mapping

Context
This lab was completed as part of NGiT Cohort 2 cybersecurity 
training program alongside the Google Cybersecurity Certificate.
Author
Damilola Adebisi | SOC Analyst
