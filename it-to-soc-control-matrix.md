# IT-to-SOC Control Matrix

Maps everyday enterprise IT and IAM tasks to what a SOC Tier-1 analyst investigates, the log evidence, and the relevant NIST controls.

- **NIST SP 800-53 Rev. 5** controls and **NIST CSF 2.0** subcategories are listed for each row.
- Windows Event IDs are for Active Directory / Windows Server. Linux equivalents come from `/var/log/auth.log` or `journalctl`.
- Items in `[brackets]` are my real details: replace them before publishing.

## Summary

| # | IT / IAM task | SOC Tier-1 equivalent | Key log evidence | NIST 800-53 | NIST CSF 2.0 |
|---|---|---|---|---|---|
| 1 | Password resets | Suspicious reset / account takeover triage | Win 4724, 4723; Linux `pam_unix(passwd:chauthtok)` | IA-5, IA-5(1) | PR.AA-01, PR.AA-03 |
| 2 | Account unlocks | Lockout, brute-force and password-spray triage | Win 4740, 4767, 4625; Linux failed SSH logins | AC-7, AC-2(12) | PR.AA-03, DE.CM-03 |
| 3 | Reported suspicious emails | Phishing triage and escalation | Email headers, mail gateway and proxy logs | IR-4, IR-6, SI-8, AT-2 | DE.AE-02, RS.AN-03, PR.AT-01 |
| 4 | Adding users to groups | Unauthorized group-membership change detection | Win 4728, 4732, 4756; Linux `usermod` entries | AC-2, AC-3, AC-6 | PR.AA-05, DE.CM-03 |
| 5 | Changing user roles | Privilege creep and risky role-change detection | Win 4728/4732, 4738, 4672 | AC-2, AC-5, AC-6, PS-5 | PR.AA-05 |

---

## 1. Password resets

**What I did:** Reset user passwords after verifying identity, using Active Directory, Checkpoint, Manageengine, about 5 per week.

**SOC Tier-1 view:** A password reset is also an attacker's favourite step in account takeover. A reset followed by a login from a new location is a classic indicator.

**Evidence:** Windows 4724 (reset by an admin), 4723 (user changed own password). Linux: `password changed for <user>` entries.

**Triage questions**
- Who performed the reset, and is that account allowed to?
- Is there a matching ticket and identity verification?
- Was there a successful login from a new IP or country right afterwards?
- Many resets by one admin in a short time?

**NIST:** IA-5 (Authenticator Management), IA-5(1) (Password-based authentication) | **CSF:** PR.AA-01, PR.AA-03

**Lab reproduction (Ubuntu):**
```bash
sudo adduser testuser
sudo passwd testuser
sudo grep -i "password changed" /var/log/auth.log
```

## 2. Account unlocks

**What I did:** Unlocked accounts after lockouts, about 10 per week.

**SOC Tier-1 view:** Lockouts are often the visible symptom of a brute-force or password-spray attack, not just a forgotten password.

**Evidence:** Windows 4740 (locked out; check *Caller Computer Name*), 4767 (unlocked), many 4625 (failed logon). Linux: repeated `Failed password` lines.

**Triage questions**
- Which machine or IP caused the lockout?
- Are multiple accounts locked from the same source (spray)?
- Did the unlock have a ticket and identity check?
- Was there a successful logon right after the failures?

**NIST:** AC-7 (Unsuccessful Logon Attempts), AC-2(12) (Account monitoring for atypical usage) | **CSF:** PR.AA-03, DE.CM-03

**Lab reproduction:** from Kali run `ssh wronguser@10.10.10.20` with wrong passwords, then on Ubuntu:
```bash
sudo grep -i "failed\|invalid" /var/log/auth.log
sudo passwd -l testuser    # lock
sudo passwd -u testuser    # unlock
```

## 3. Reported suspicious emails

**What I did:** Reviewed emails reported by users and blocked, escalated and advised, using tool, Proofpoint and Exchange.

**SOC Tier-1 view:** This is Tier-1 phishing triage: inspect headers and links, find who else received it, decide true or false positive, and escalate if someone clicked.

**Evidence:** Email headers (SPF, DKIM, DMARC results), URL and attachment reputation, mail gateway and proxy logs.

**Triage questions**
- Does the sender domain match SPF/DKIM/DMARC?
- Who else received it, and who clicked or opened?
- Does it need blocking, mailbox purging, or a password reset?

**NIST:** IR-4 (Incident Handling), IR-6 (Incident Reporting), SI-8 (Spam Protection), AT-2 (Literacy Training) | **CSF:** DE.AE-02, RS.AN-03, PR.AT-01
---

## 4. Adding users to groups

**What I did:** Added users to security groups based on approved requests, about 15 per week.

**SOC Tier-1 view:** Group membership is how access is granted. Unapproved additions to privileged groups are a top privilege-escalation indicator.

**Evidence:** Windows 4728 (global group), 4732 (local group), 4756 (universal group). Linux `usermod` / `gpasswd` entries and `sudo` command logs.

**Triage questions**
- Was it approved (ticket or request)?
- Who made the change, and is that normal for them?
- Is the group privileged (Domain Admins or local Administrators)?
- Done out of hours, or right after a suspicious login?

**NIST:** AC-2 (Account Management), AC-3 (Access Enforcement), AC-6 (Least Privilege) | **CSF:** PR.AA-05, DE.CM-03

**Lab reproduction (Ubuntu):**
```bash
sudo usermod -aG sudo testuser
id testuser
sudo grep -i "usermod\|add '" /var/log/auth.log
```

## 5. Changing user roles

**What I did:** Updated access when users changed roles or teams, about 2 per month.

**SOC Tier-1 view:** Role changes that don't remove old access cause privilege creep. Unexpected role changes can also signal insider risk or account abuse.

**Evidence:** Windows 4728/4732 (group add), 4729/4733 (group remove), 4738 (account changed), 4672 (special privileges assigned).

**Triage questions**
- Was old access removed, or only new access added?
- Does the new access conflict with the user's duties (separation of duties)?
- Any unusual data access soon after the change?

**NIST:** AC-2 (Account Management), AC-5 (Separation of Duties), AC-6 (Least Privilege), PS-5 (Personnel Transfer) | **CSF:** PR.AA-05

**Lab reproduction (Ubuntu):**
```bash
sudo gpasswd -d testuser sudo       # remove old access
sudo usermod -aG adm testuser       # add new access
id testuser
```

