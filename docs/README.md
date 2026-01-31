# Investigation Notes (Triage)

## 1. Alert Summary
- Alert type: Suspicious login / unfamiliar IP
- Affected user: yumi.n (simulated)
- Source IP: 185.22.14.90 (Country=RU)
- MFA status: Not enabled

## 2. Quick Validation Checks
- Checked for repeated failures followed by success
- Checked for password change attempts
- Checked for post-login actions (mailbox access)
- Checked for additional logins from normal location (SG)

## 3. Key Observations
- Multiple failed logins followed by a successful login from RU IP
- Mailbox accessed from RU IP after success login
- Legitimate login also occurred from SG shortly after
- Risk: possible account compromise OR suspicious session reuse

## 4. Containment Recommendations (Playbook)
- Force password reset
- Enable MFA
- Revoke active sessions
- Block suspicious IP temporarily (if applicable)
- Review mailbox rules and forwarding settings

## 5. Evidence Handling Notes
- Logs stored under evidence/logs/
- Findings documented in report/Incident_Report.md
