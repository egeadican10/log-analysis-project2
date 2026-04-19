
# Full Attack Detection & Log Analysis Project

## Description
This project simulates a multi-stage cyber attack and analyzes system logs to detect malicious activity. The goal is to identify attack patterns, reconstruct the attack chain, and apply detection and response techniques.

---

## Attack Scenario
The attacker performs the following steps:

- Reconnaissance (searching for admin panel)
- Brute force attack on login
- Successful authentication
- Post-login activity
- Privilege escalation attempt

---

## Sample Log

```
2026-04-18 09:59:58 [INFO] GET /admin
2026-04-18 10:00:00 [INFO] GET /login

2026-04-18 10:00:10 [WARN] Login failed (admin)
2026-04-18 10:00:11 [WARN] Login failed (admin)
2026-04-18 10:00:12 [WARN] Login failed (admin)

2026-04-18 10:00:20 [INFO] Login success (admin)

2026-04-18 10:00:25 [INFO] GET /dashboard
2026-04-18 10:00:30 [INFO] GET /settings

2026-04-18 10:00:40 [ERROR] Permission denied /root
```

---

## Attack Chain

1. Reconnaissance → Admin panel discovery  
2. Brute Force → Multiple login attempts  
3. Initial Access → Successful authentication  
4. Post Activity → System navigation  
5. Privilege Escalation → Root access attempt  

---

## Analysis

The logs indicate that the attacker initially performed reconnaissance to locate the admin panel. This was followed by multiple failed login attempts, suggesting a brute force attack. A successful login indicates account compromise. After gaining access, the attacker navigated through the system and attempted privilege escalation.

---

## Detection Logic

```
IF failed_login > 3 AND success_login
THEN brute_force_attack

IF login_success AND root_attempt
THEN privilege_escalation
```

---

## Incident Response

- Block suspicious IP address  
- Reset compromised account credentials  
- Monitor login attempts  
- Enable multi-factor authentication (MFA)  

---

## Forensic Timeline

```
10:00 → Brute force attempts started  
10:00:20 → Successful login  
10:00:25 → System access (dashboard)  
10:00:40 → Privilege escalation attempt  
```

---

## Skills Demonstrated

- Log Analysis  
- Attack Detection  
- Pattern Recognition  
- Attack Chain Reconstruction  
- Incident Response  
- Basic Digital Forensics  
