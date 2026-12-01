# Day 1 — Who's Home?

> *McSkidy isn't alone in Wareville. Can she find out who's home by assessing user accounts?*

| | |
|---|---|
| **Room** | [Who's Home?](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91) |
| **Event** | TryHackMe Advent of Cyber 2026, Day 1 |
| **Difficulty / Time** | Easy · ~30 min |
| **Platform** | Windows workstation |
| **Skills** | Local account review, Windows Security log analysis, containment |
| **Completed** | 01/12/2026 |

> ⚠️ Answers and the flag are redacted. Try the room yourself first.

---

## TL;DR

Someone was on McSkidy's workstation after Wareville emptied out for the night. I listed the local accounts and admins, then used Windows Security events **4720** (account created) and **4624** (successful logon) to build a list of suspects. I checked each suspect's alibi against the office Notice Board and Mail. Every suspect had a legitimate reason to be there except one: **`betti_user` (Betti Dangs)**. It was created at 23:47 using the shared Administrator account and used for an RDP logon less than five minutes later. I disabled that account to contain the threat and got the flag.

---

## 1. Scenario

Wareville emptied out at **18:00 on 30 November**, and McSkidy logged back in at **08:00 on 1 December**. Somewhere in the accounts on her machine was one that didn't belong. The task was to find it using only the built-in Windows tools and lock it out.

## 2. Investigation

### Step 1 — Who has access?

**Tool:** Local Users and Groups (`lusrmgr.msc`) → **Users**

**Why:** Before looking for an intruder, I need a baseline of every account on the machine. You can't spot what doesn't belong until you know what's there.

![Local users](./images/01-local-users.png)

The machine had eight accounts: the built-in `Administrator` and `Guest`, a service account `svc_backup` (*Nightly backup service account*), and five named users:

| Account | Full name | Description |
|---------|-----------|-------------|
| `McSkidy_Admin` | McSkidy | SOC Lead |
| `vihari` | Vihari | IT Lead |
| `holly` | Holly | Town Records |
| `buzz` | Buzz | *(blank)* |
| `betti_user` | Betti Dangs | *(blank)* |

The first red flag was already visible: `betti_user` has a full name but **no description**, and its naming style (`_user`) doesn't match the other staff accounts.

### Step 2 — Who are the admins?

**Tool:** Local Users and Groups → **Groups → Administrators**

**Why:** Admin accounts can install software, create other users, turn off security tools and clear logs. An attacker with admin rights can do anything, so this group needs checking straight away.

### Step 3 — Who's new? (Event ID 4720)

**Tool:** Event Viewer → Security log → **Filter Current Log** → Event ID `4720`

**Why:** The Users list only shows the accounts that exist *now*. Event 4720 (*A user account was created*) records **when** each account was made and, in the Subject field, **which account created it**. That tells me who created each one, and that's where an intruder shows up.

![Filtering for 4720](./images/02-filter-4720.png)

The filter returned three account-creation events. I opened each one and read the **Subject** (who created it) and **New Account** (what was created):

| Logged | Created by (Subject) | New account |
|--------|----------------------|-------------|
| 18/11/2026 11:20:14 | `vihari` (IT Lead) | `holly` |
| 29/11/2026 **23:47:36** | **`Administrator`** | **`betti_user`** |
| 30/11/2026 10:05:22 | `vihari` (IT Lead) | `buzz` |

![4720: buzz created by vihari](./images/03-4720-buzz.png)

![4720: betti_user created by Administrator](./images/04-4720-betti.png)

![4720: holly created by vihari](./images/05-4720-holly.png)

Two of the three accounts were created by the IT Lead during working hours, which is what normal onboarding looks like. `betti_user` stands out: it was created **just before midnight** using the shared built-in **Administrator** account instead of a named admin. Using a shared account hides who actually did it.

### Step 4 — Who was active last night? (Event ID 4624)

**Tool:** Event Viewer → Security log → Filter → Event ID `4624`

**Why:** An account existing doesn't mean it was used. Event 4624 (*An account was successfully logged on*) shows who actually signed in. I only kept logons between **18:00 on 30/11** and McSkidy's own login at **08:00 on 01/12**, when nobody should have been at the machine.

> The lab uses day/month dates, so `01/12/2026` is 1 December, not 12 January. It's easy to misread this if you're used to US-format timestamps.

The filter returned 12 logon events. Going through them, one stood out straight away:

![4624: betti_user RDP logon](./images/06-4624-betti-rdp.png)

| Logged | Account | Logon Type |
|--------|---------|------------|
| 29/11/2026 23:52:10 | `betti_user` | **10 (Remote, i.e. RDP)** |

`betti_user` logged on over **RDP** just **4 minutes 34 seconds** after the account was created. Taken together:

> **23:47:36** Administrator creates `betti_user` → **23:52:10** `betti_user` logs in remotely over RDP

That's the classic persistence pattern: create a backdoor account, then use it straight away from another machine.

### Step 5 — Checking the alibis

**Tools:** Notice Board and Mail on the desktop

**Why:** Logs tell you *what* happened, not *whether it was allowed*. New starters get accounts, and people sometimes work late. Before calling something malicious, a SOC analyst checks it against business context, such as a change ticket, an HR announcement or a message from a manager. Skipping this step leads to false positives and to locking out real staff.

I went through every account from Steps 3 and 4:

- `holly` and `buzz` were created by the IT Lead during the day, and both had a clear, legitimate reason in the Notice Board or Mail.
- The other overnight logons were also explained.
- **`betti_user` (Betti Dangs)** had **no explanation anywhere**: no announcement, no email, nobody who asked for the account.

| Evidence | `betti_user` |
|----------|-------------|
| Created by | Shared `Administrator` account, not a named admin |
| Created at | 23:47, outside business hours |
| First use | RDP logon 4.5 minutes later |
| Description | Blank |
| Business reason | None found |

That made `betti_user` the imposter.

### Step 6 — Containment

**Tool:** Local Users and Groups → `betti_user` → General tab → **Account is disabled** → Apply

**Why disable instead of delete:** Disabling stops the account from being used immediately, and it can be undone if I've got it wrong. It also keeps the account's SID, group memberships and history intact for the rest of the investigation. Deleting it would destroy evidence.

The flag was shown once the right account was disabled.

## 3. Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Who is the Employee of the Month? | `REDACTED` |
| 2 | Who is the new intern? | `REDACTED` |
| 3 | What is the flag you receive after disabling the imposter's account? | `THM{REDACTED}` |

## 4. Tools & alternatives

The room uses GUI tools, but the same checks can be run from the command line, which is quicker and easier to script:

| Task | GUI (used in room) | PowerShell / CMD alternative |
|------|--------------------|------------------------------|
| List users | Local Users and Groups | `Get-LocalUser` · `net user` |
| List admins | Groups → Administrators | `Get-LocalGroupMember Administrators` · `net localgroup administrators` |
| Account creation | Event Viewer, filter 4720 | `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4720}` |
| Overnight logons | Event Viewer, filter 4624 | `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624; StartTime='2026-11-30 18:00'; EndTime='2026-12-01 08:00'}` |
| Disable account | Account is disabled | `Disable-LocalUser -Name betti_user` · `net user betti_user /active:no` |

In a real SOC you wouldn't log in to each machine. These logs go to a SIEM and you search across every host at once, for example in Splunk:

```spl
index=wineventlog (EventCode=4720 OR EventCode=4732)
| table _time, host, SubjectUserName, TargetUserName, EventCode
| sort _time
```

or in Microsoft Sentinel (KQL):

```kql
SecurityEvent
| where EventID in (4720, 4732)
| project TimeGenerated, Computer, SubjectUserName, TargetUserName, EventID
| order by TimeGenerated asc
```

## 5. Defender's view

**Event IDs to monitor:**

| Event ID | Meaning | Why it matters |
|----------|---------|----------------|
| 4720 | User account created | New accounts outside a change process are a classic persistence technique |
| 4732 | Member added to a security-enabled local group | Being added to Administrators is the moment an account becomes dangerous |
| 4624 | Successful logon | Check the time and the **Logon Type** (2 = interactive, 3 = network, 10 = RDP) |
| 4725 | User account disabled | My containment action. It leaves an audit trail |

**MITRE ATT&CK mapping:**

- **T1136.001** — Create Account: Local Account
- **T1098** — Account Manipulation (being added to Administrators)
- **T1078.003** — Valid Accounts: Local Accounts (logging on with the rogue account)

**Detection idea:** alert when an account is created **and** added to Administrators within a short window, especially outside business hours or without a matching change ticket.

**Root cause:** the room hints that the intruder got admin access through a password weakness. That's covered on Day 2.

## 6. Key takeaways

1. **An account on its own proves nothing.** It looks like any other account; context is what reveals an intruder: who created it, when it was used, and whether anyone expected it.
2. **4720 → 4732 → 4624 tells the story of an account:** created, given privileges, then used.
3. **Check business context before acting.** Most "suspicious" accounts had an innocent explanation. Only one didn't.
4. **Contain first, investigate after.** Disabling the account stops the threat and keeps the evidence.

---

*Part of my [Advent of Cyber 2026 write-ups](../README.md) · [LinkedIn](https://www.linkedin.com/in/vimalkanth-veerakumar)*
