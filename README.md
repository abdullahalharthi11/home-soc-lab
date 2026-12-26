# Home SOC Lab

A home Security Operations Center (SOC) lab for detecting failed login attempts and mapping them to MITRE ATT&CK.

## Tools
- Wazuh 4.14.12 (SIEM and XDR)
- Ubuntu Server 26.04.1 (Wazuh Server)
- Kali Linux (Agent and attacker)
- VirtualBox (lab environment)

## Network
- Wazuh Server: 192.168.56.10 (Host-only)
- Kali: 192.168.56.105 (Host-only)

## Tests
1. Generated failed login attempts on Kali.
2. Scanned the Wazuh server from Kali with Nmap.
3. Used sudo commands to test privilege escalation detection.

## Results
- Detected failed login events (Rules 5503 and 5557).
- Mapped events to MITRE ATT&CK techniques: T1110.001, T1548.003, and T1078.
- 48 events mapped to MITRE ATT&CK.

## Notes
This lab is for educational purposes. All machines are isolated on a Host-only network.
