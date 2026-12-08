# Day 5 — Open House

| | |
|---|---|
| **Event** | [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26), Day 5 |
| **Difficulty** | Easy |
| **Platform** | TryHackMe AttackBox (Firefox + terminal) against a web server |
| **Skills** | OSINT, web reconnaissance, document metadata analysis |
| **Completed** | 08/12/2026 |

> ⚠️ Answers and the flag are redacted. Try the room yourself first.

---

## TL;DR

The target was **The Wareville Gazette** website. Without any exploits, using only what the site publishes, I followed a chain of small information leaks:

1. **`robots.txt`** pointed straight at a "hidden" directory, `/archive/`.
2. **`/archive/`**, a page "not linked from the public site", listed staff **usernames** alongside personal details.
3. **`exiftool`** on a PDF from the archive revealed the **author's username** in the document metadata.

None of these is serious on its own. Together, they give an attacker a valid username format and a target list. That's what OSINT is about.

---

## 1. The public site

![Front page](./images/01-front-page.png)

The front page is a normal local news site. Two details are worth noting for context: a story about the town-wide holiday email (the phishing campaign from Day 3), and a notice that the **subscriber portal has moved in house**, with subscribers keeping their existing logins. That's a reminder that the organisation has a login-protected system, and that usernames matter.

## 2. `robots.txt`: a sign pointing to the hidden room

```text
User-agent: *
Allow: /
Disallow: /archive/
```

![robots.txt](./images/02-robots-txt.png)

**Why check it:** `robots.txt` tells search engines which paths **not to index**. It's one of the first files checked in any web assessment, because admins often list exactly the paths they'd rather nobody saw.

**The problem:** it's a *request* to well-behaved crawlers, **not access control**. Anyone can open `/archive/`, and listing it there advertises that it exists.

**Alternatives:** `sitemap.xml` (can list unlinked pages), the Wayback Machine (old versions of the site), and directory brute-forcing tools such as `gobuster` or `ffuf`, which guess common paths.

## 3. `/archive/`: "Not linked from the public site"

![Contributor archive](./images/03-archive-page.png)

The page describes itself as an *internal reference for the newsdesk*, but it's publicly reachable. It shows:

- **Byline handles**, which are the usernames used "in the copy system and on filed documents": `mholloway`, `jfrostwood`, `pdanniston`, `amarchetti`
- A short bio of each staff member
- A **Filed documents** section linking to *Annual Report 2025 (PDF)*

**Why it matters:** it confirms the **username format** (first initial + surname) and maps usernames to real people and roles. "Security through obscurity" (not linking a page) is not access control.

## 4. Document metadata with `exiftool`

I downloaded the annual report and ran:

```bash
exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
```

![exiftool output](./images/04-exiftool-metadata.png)

| Field | Value | What it tells an investigator |
|-------|-------|-------------------------------|
| **Author** | `jfrostwood` | The internal username of the person who created the file |
| Creator / Producer | Microsoft Word | The software in use internally |
| Create / Modify Date | 2025-11-14 09:42:17 | When the document was written |
| Title / Subject | Annual Report 2025 / Circulation and readership review | What it covers |

**Why `exiftool`:** documents carry hidden metadata (author, software, dates, sometimes file paths or GPS coordinates) that most people never see. `exiftool` reads it from almost any file type.

**Alternatives:** `pdfinfo` (PDFs only), `strings` (a quick, rough look), and FOCA (downloads and analyses every document on a site in bulk).

**The link:** the metadata confirms that `jfrostwood` is a real, active username, not just a byline on a web page.

---

## Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | | `REDACTED` |
| 2 | Flag | `THM{REDACTED}` |

## Defender's view

| Leak | Fix |
|------|-----|
| Sensitive path listed in `robots.txt` | Never use `robots.txt` to hide anything. Protect internal pages with **authentication**, and leave them out of `robots.txt` completely |
| Internal page publicly reachable | Put internal references behind a login or VPN, and review what's exposed (e.g. regular external attack-surface scans) |
| Usernames and personal details published together | Don't publish internal account names. Use display names, and keep usernames different from email or byline formats where possible |
| Author metadata in published documents | **Strip metadata before publishing**: Word's *Inspect Document*, `exiftool -all= file.pdf`, or an automatic sanitising step in the publishing workflow |

**How it connects to the earlier days:** a confirmed username format plus staff names is the raw material for **password guessing** (Day 2) and **targeted phishing** (Day 3). This is why reconnaissance is the first stage of most attacks, and why reducing your public footprint is a real defence.

**MITRE ATT&CK (Reconnaissance):**

- **T1593.002** — Search Open Websites/Domains: Search Engines
- **T1594** — Search Victim-Owned Websites
- **T1589.003** — Gather Victim Identity Information: Employee Names
- **T1589.001** — Gather Victim Identity Information: Credentials (here, usernames)

**What a SOC might see:** reconnaissance is often quiet, but web server logs can show requests for `robots.txt` followed straight away by the disallowed paths, or bursts of 404s from directory brute-forcing. Both are worth noting as early warning signs.

## Key takeaways

1. **`robots.txt` is not security.** It can tell attackers exactly where to look.
2. **Not linking a page doesn't hide it.** Use real access control.
3. **Files say more than their content.** Check and strip metadata before publishing.
4. **Small leaks add up.** A path, a list of names and an author field together give an attacker a target list.

---

*Part of my [Advent of Cyber 2026 write-ups](../README.md) · [LinkedIn](https://www.linkedin.com/in/vimalkanth-veerakumar)*
