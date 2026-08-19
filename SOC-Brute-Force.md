## 📋 Incident Report Exercise (Real SOC)
-------------------------------------------------------------------------------------
```
4625 × 300

User:
Administrator

Source IP:
10.10.10.50

↓

4624

↓

4672

↓

powershell.exe -enc

↓

Connection to 185.99.88.10
```


## Incident Summary:

A possible successful brute force attack was observed against the Administrator account. Multiple failed login attempts (4625) were followed by a successful login (4624). Privileged account activity (4672) and PowerShell execution were observed. The system subsequently initiated an outbound connection to an external IP address.

**Evidence:**

Source IP: 10.10.10.50 \
User: Administrator \
Destination IP: 185.99.88.10 \
Events: 4625, 4624, 4672, 4688 \
Process: powershell.exe -enc 

**MITRE Mapping**:

T1110 – Brute Force \
T1078 – Valid Accounts \
T1059.001 – PowerShell 

**Severity:**

Critical

**Recommendation:**__

Isolate the affected host from the network. \
Reset Administrator credentials. \
Investigate PowerShell activity. \
Analyze the external connection. \
Perform malware and forensic analysis. \
Escalate to Incident Response team. 
