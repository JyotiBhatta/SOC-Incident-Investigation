# SOC Incident Investigation Project

Author: Jyoti Bhatta  
Role: Aspiring Cybersecurity Analyst  
Certifications: Security+ | CySA+  

## Scenario
A company detected unusual login attempts on its internal system.  
Multiple failed logins were observed from an unknown IP address.

The SOC team began investigating the activity to determine whether it was a brute-force attack.

## Investigation Steps

### 1. Identify Suspicious Activity
Security logs showed repeated login attempts within a short time period.

Example log entry:

Failed login attempt  
Username: admin  
IP: 185.234.21.12  
Timestamp: 2026-03-05 09:42

### 2. Analyze Indicators of Compromise (IOC)

Suspicious indicators identified:

- Repeated failed login attempts
- Unknown external IP address
- Rapid login attempts indicating automation

### 3. Threat Assessment

Possible attack type:

Brute Force Attack

Attackers attempt many password combinations to gain unauthorized access.

### 4. Mitigation Actions

Recommended actions:

- Block malicious IP address
- Enable multi-factor authentication
- Implement account lockout policy
- Monitor further login attempts

### 5. Lessons Learned

Organizations should implement strong authentication mechanisms and monitoring systems to detect unauthorized access attempts early.

## Skills Demonstrated

- Log analysis
- Threat identification
- Incident response procedures
- Security monitoring
