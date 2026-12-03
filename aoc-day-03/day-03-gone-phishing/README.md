# Day 3 — Gone Phishing

| | |
|---|---|
| **Event** | [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26), Day 3 |
| **Difficulty** | Easy |
| **Platform** | Browser-based inbox simulation |
| **Skills** | Phishing triage: sender analysis, lookalike domains, social engineering cues |
| **Completed** | 03/12/2026 |

> ⚠️ Answers and the flag are redacted. Try the room yourself first.

---

## TL;DR

I triaged **11 emails** in a simulated inbox, marking each one as **phish** or **safe**. Below are three phishing techniques and one safe email that show the method. In every case the giveaway was the **real sender domain and where the link goes**, not how professional the email looked.

## The hook: a fake prize draw

The room opens with a "TryHackMe Daily Prize Draw" claiming I'd won an **iPhone 17 Pro Max**, with a **countdown timer** to claim it.

![Prize draw phish](./images/02-prize-draw-reported.png)

It's convincing because of the **branding** (THM logo and colours), the **urgency** (a timer so you act before you think) and the **prize** (specific and desirable). The giveaways are that real THM prizes appear in your dashboard, not inside a task, and that any prize asking you to "confirm your details" is a red flag. It's a fitting trick to play during an event that really does have prize draws.

## Three emails, three techniques

| # | Email | Verdict | Technique | Clue |
|---|-------|---------|-----------|------|
| 1 | Held package, pay to release | 🎣 Phish | **Typosquatting** | `warevile-post.thm` is missing an **l** from `wareville` |
| 2 | "TBFC Cloud Drive Billing" renewal | 🎣 Phish | **Display-name spoofing** | Trusted name, but the address is `cloud-tbfc-renew.info` |
| 3 | 1:1 invite from my manager | ✅ Safe | — | Real `wareville.thm` address matching the display name |

### 1. Typosquatting: `warevile-post.thm`

![Typosquat](./images/03-typosquat-warevile-post.png)

- The domain is one letter off the real one, so it looks right at a glance.
- Couriers don't email a payment link to release a held parcel.
- "Dear Customer" with no order or tracking number means it was sent to a large list.

### 2. Display-name spoofing: "TBFC Cloud Drive Billing"

![Display-name spoof](./images/04-display-name-spoof-billing.png)

- The **display name** is trusted; the **address behind it** (`cloud-tbfc-renew.info`) is a domain TBFC has never owned. Email clients show the name first, and phones often hide the address completely.
- A scary warning followed by an **80% discount** is designed to get you clicking before you think.
- The renewal link never goes to `wareville.thm`.

### 3. Safe: the manager's 1:1 invite

![Safe email](./images/05-safe-manager-invite.png)

- Sent from my manager's real `wareville.thm` address, matching the display name exactly.
- Routine and recurring: nothing urgent, and no payment or credential request.
- The calendar link goes to the real domain.

**Why this one matters:** triage is about accuracy, not suspicion. Every false positive wastes analyst time and teaches users to ignore warnings.

## My triage checklist

1. **Who really sent it?** Compare the display name with the actual address and domain.
2. **Where does the link go?** Hover before clicking. Does it go to the organisation's real domain?
3. **What is it asking for?** Payment, credentials, MFA codes or "confirm your details" are red flags.
4. **How does it make me feel?** Urgency, fear or a too-good-to-be-true reward are pressure tactics.
5. **Is it expected?** Does it match something I'm actually waiting for, with details only the real sender would know?

## Defender's view (SOC angle)

Spotting the phish is the user's job. Here's what a SOC analyst does when one is reported:

| Step | What to check | Tools / alternatives |
|------|---------------|----------------------|
| Headers | `Return-Path`, `Received` chain, **SPF / DKIM / DMARC** results | Message header analysers (MXToolbox, Google Admin Toolbox) |
| URLs | Where the link really goes, without clicking it | urlscan.io, VirusTotal, CyberChef (to decode obfuscated links) |
| Domain | Age and registration. Lookalike domains are usually days old | WHOIS lookup; **dnstwist** to find lookalikes of your own domain |
| Scope | Who else received the same email | Microsoft Defender Threat Explorer / message trace |
| Contain | Remove it from all mailboxes, block the sender and domain | Email gateway, Defender for Office 365 |
| Impact | Did anyone click or enter credentials? | Proxy and DNS logs, sign-in logs; reset passwords if so |

**MITRE ATT&CK:**

- **T1566.002** — Phishing: Spearphishing Link
- **T1656** — Impersonation
- **T1583.001** — Acquire Infrastructure: Domains (lookalike domains)

## Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Flag | `THM{REDACTED}` |

## Key takeaways

1. **The display name is not the sender.** Always check the real address and domain.
2. **One letter makes all the difference.** Read domains slowly: `warevile` ≠ `wareville`.
3. **Urgency is a tactic.** Countdowns and "act now" warnings exist to stop you thinking.
4. **Knowing what's safe matters too.** Good triage avoids false positives as well as catching phish.

---

*Part of my [Advent of Cyber 2026 write-ups](../README.md) · [LinkedIn](https://www.linkedin.com/in/vimalkanth-veerakumar)*
