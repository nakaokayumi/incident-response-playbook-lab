# Incident Report: Suspicious Login Activity

## Incident ID
IR-2026-001 (Simulated)

## Date/Time Detected
2026-01-28 09:12 (SGT)

## Summary
A suspicious login event was identified for a user account showing repeated failed logins followed by a successful login from an unfamiliar overseas IP. Subsequent mailbox access from the same IP increased likelihood of account compromise.

## Severity
Medium (Potential account compromise; no confirmed lateral movement)

## Evidence
- Log file: evidence/logs/suspicious_login.log
- Indicators:
  - IP: 185.22.14.90
  - Pattern: FAIL → SUCCESS → mailbox access
  - MFA: Not enabled

## Timeline (Key Events)
| Time (SGT) | Event |
|---|---|
| 09:12 | Multiple failed logins from RU IP |
| 09:12 | Successful login from RU IP (MFA not enabled) |
| 09:13 | Password change attempt failed |
| 09:16 | Mailbox access from RU IP |
| 09:15 | Separate successful login from SG IP |

## Analysis
The pattern suggests credential guessing or credential reuse followed by successful authentication. Mailbox access is consistent with potential data exposure. Presence of a SG login shortly after may indicate the real user logging in unaware, or attacker session overlap.

## Recommended Actions
1. Reset password for the affected account and revoke active sessions.
2. Enable MFA for the account.
3. Review mailbox rules/forwarding settings for persistence.
4. Monitor for further logins from suspicious IP ranges.

## Lessons Learned
- MFA would significantly reduce risk of credential-based attacks.
- Clear triage playbooks speed up decision-making under time pressure.
