# Day 2 — Key Under the Mat

> *A weak password is like leaving the key under the doormat: the first place anyone looks.*

| | |
|---|---|
| **Event** | [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26), Day 2 |
| **Difficulty** | Easy |
| **Platform** | Browser-based simulation (PASSSEC) |
| **Skills** | Password strength, OSINT-based guessing, credential reuse, password managers |
| **Completed** | 02/12/2026 |

> ⚠️ Answers and the flag are redacted. Try the room yourself first.

---

## TL;DR

This room flips the usual view: you play the **attacker** to see why weak passwords fall. I:

1. Judged 20 passwords against an attacker's cracking checklist: **survives or cracked** (20/20).
2. Guessed three people's passwords **using only their public social media posts**, on the first try each time (3/3).
3. Took one **stolen login** and tried it on four other sites. Two of them let me in, because the password was reused.
4. Fixed it with a **password manager**: one strong master password, and a unique generated password for every site.

The lesson: a password's strength isn't about how complicated it looks. What matters is whether it's **long, random, unique, and not about you**.

---

## Part 1 — The Break-In (would it survive the checklist?)

I sorted 20 passwords by whether they'd survive an attacker's cracking checklist. I scored **20/20**.

![20 passwords](./images/05-checklist-20-passwords.png)
![Results](./images/06-checklist-results.png)

The checklist an attacker runs, in order, and what it catches:

| Checklist step | Example caught | Why it falls |
|----------------|----------------|--------------|
| **Famous-passwords list** | `123456`, `iloveyou`, `qwerty123` | In every breach list. Tried first, cracked instantly |
| **Dictionary words** | `elephant`, `dolphin` | A single dictionary word takes seconds |
| **Word + year** | `Soccer2019`, `Tiger2024`, `Adm1n2020` | Capital first letter + word + year is the most common pattern there is |
| **Symbol/number swaps (leetspeak)** | `P@ssword`, `Adm1n2020` | Swap `@`→`a`, `1`→`i` back and it's `password` / `admin`. Cracking tools apply these rules automatically |
| **Brute force (every combination)** | `kX9!q` | Fully random, but only 5 characters long |

And the passwords that **survived**:

| Password | Why it survives |
|----------|-----------------|
| `gecko harbor lantern comet`, `otter maple river cloud`, `quiet glacier violin nine` | Four random, unrelated words: long, and nothing to shortcut |
| `b3Kx9mQwZaFtrQp`, `jL8wQznFtkPa3xR`, `7yQ$mK2pLxRt9nZ` | Long and fully random |
| `zprmvqxutbnhskcw`, `xhqzvupmertbn` | Lowercase only, but long and random enough on their own |

### The maths behind it

Strength comes from **length × randomness**, not from adding a symbol:

| Password | Search space | Approx. entropy |
|----------|--------------|-----------------|
| `kX9!q` (5 random chars from all 95 printable characters) | 95⁵ ≈ 7.7 billion | **~33 bits**: cracked quickly offline |
| 4 random words from a 7,776-word list (Diceware) | 7,776⁴ ≈ 3.7 × 10¹⁵ | **~52 bits** |
| 13 random lowercase letters | 26¹³ ≈ 2.5 × 10¹⁸ | **~61 bits** |
| 16 random letters + digits | 62¹⁶ ≈ 4.8 × 10²⁸ | **~95 bits** |

This only holds when the characters or words are **chosen at random**. `Tiger2024` is 9 characters, but in practice it has nowhere near 9 random characters' worth of strength, because it follows a predictable pattern.

---

## Part 2 — The Stalker's Notebook (OSINT password guessing)

### How the attacker thinks

The challenge starts with Elf Maya's public profile. Her posts mention her dog **Coco**, turning **32** (so born in **1994**), the **Tigers** and **Bristol**. The attacker turns every detail into guesses (`Coco`, `Coco1`, `Coco!`, `Maya1994`, `Tigers94`, `Bristol30`...).

Maya thought she was being clever with `C0co1994`, swapping the O for a zero. It was still on the guess list, because attackers try those swaps automatically.

![Attacker's guess list for Maya](./images/01-osint-maya-guess-list.png)

### My turn: three profiles, five attempts each

| Profile | Clues in the posts | My first guess | Result |
|---------|--------------------|----------------|--------|
| Elf Jake T. | *"Meet Bessie, my new (used) Mustang!"* · *"Class of 2015"* | `bessie2015` | ✅ Correct |
| Elf Priya K. | *"Milo is judging me again"* (cat) · *"7 years married… 2019"* | `milo2019` | ✅ Correct |
| Elf Tom R. | His own name · *"State champs in 2011"* | `tom2011` | ✅ Correct |

**Score: 3/3, each on the first attempt.**

![Jake](./images/02-osint-jake.png)
![Priya](./images/03-osint-priya.png)
![Tom](./images/04-osint-tom.png)

**Why this works:** people build passwords from what matters to them (**a pet, a partner, a car or a team, plus a meaningful year**), and they post exactly those things publicly. The pattern `name + year` is so common that an attacker only needs a handful of guesses.

**Why it matters for a SOC:** this isn't just a home-user problem. Attackers profile employees on LinkedIn and social media before a targeted attack. With only 5 attempts, they don't need to trigger an account lockout to get in.

---

## Part 3 — The Spare Key (credential reuse)

### The attack

I was given Elf Sam's **stolen login** from a breach: `sam.rivera@example.com / Sunshine2015`. My job as the attacker was to try it on each of his other sites: **MailBox, NorthBank, Snapgram and ShopMart**.

**Result: I broke into 2 of the 4: MailBox and Snapgram.** Sam had reused the same password on both. NorthBank and ShopMart had unique passwords, so the stolen one didn't work there.

![Stolen login reused](./images/07-stolen-login-reuse.png)

The worst one was **MailBox**. Email is the master key: from his inbox, an attacker can click "Forgot password" on every other site and take those over too, even the ones with unique passwords.

This attack is called **credential stuffing**: taking username/password pairs leaked from one breach and trying them automatically on other services. It needs no hacking skill at all, just reuse.

### The fix: a password manager

I then created a vault for Sam with **one strong master password**, and used **Generate** to give each reused account a new, unique, random password:

![Password vault](./images/08-password-vault.png)

| Account | Before | After |
|---------|--------|-------|
| MailBox | Reused | Unique, generated |
| Snapgram | Reused | Unique, generated |
| PizzaGo | Reused | Unique, generated |
| NorthBank | Already unique | Unchanged |
| ShopMart | Already unique | Unchanged |

With every password unique, the stolen `Sunshine2015` no longer opens anything else, so a breach at one site only exposes that one site.

**MFA is the second layer.** Even if a password is guessed, cracked or stolen, multi-factor authentication means the password alone isn't enough to log in. That's the final point of this challenge: unique passwords limit the damage, and MFA stops a stolen password from working at all.

---

## Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | What is the flag for *The Break-In* challenge? | `THM{REDACTED}` |
| 2 | What is the flag for *The Stalker's Notebook* challenge? | `THM{REDACTED}` |
| 3 | What is the flag for *The Spare Key* challenge? | `THM{REDACTED}` |

## Tools & alternatives

The room is a simulation, but each part maps to real tools:

| What the room simulated | Real attacker tool | Real defender tool |
|-------------------------|--------------------|--------------------|
| Guessing from social media profiles | **CUPP** (builds a wordlist from a target's personal details), **CeWL** (wordlist from a website) | Security awareness training, OSINT review of your own staff's exposure |
| The cracking checklist (common list → dictionary → rules → brute force) | **Hashcat** / **John the Ripper** with wordlists like `rockyou.txt` and rule files (e.g. `best64.rule`) for leetspeak swaps | Password audit of your own AD hashes (e.g. DSInternals), banned-password lists like **Entra ID Password Protection** |
| Trying a stolen login on other sites | Credential-stuffing tools with combo lists from breaches | **Have I Been Pwned** breach checks, MFA, rate limiting |
| Fixing reuse | | Password managers: **Bitwarden**, **1Password**, **KeePassXC** |

## Defender's view (SOC angle)

**What credential attacks look like in the logs:**

| Attack | What you'll see | Windows Event IDs |
|--------|-----------------|-------------------|
| Brute force | Many failed logons for **one account** | 4625 (failed logon), 4740 (account locked out) |
| Password spraying | **One or two** common passwords tried against **many accounts**, staying under the lockout limit | Lots of 4625 across many usernames from one source |
| Credential stuffing | Many different user/password pairs from a pool of IPs, then a **successful login** | 4625 followed by **4624** for the same account |
| Targeted OSINT guess | A few failures, then success, often from an unusual location | 4625 → 4624, then unusual activity |

Failure reasons in event 4625 help separate them: status `0xC000006A` means the username exists but the password was wrong, and `0xC0000064` means the username doesn't exist (a sign of guessing usernames).

**Example detection (Splunk): password spraying**

```spl
index=wineventlog EventCode=4625
| bin _time span=10m
| stats dc(TargetUserName) AS users_tried, count BY _time, IpAddress
| where users_tried > 10
```

**Example detection (Sentinel KQL): failures followed by success**

```kql
SecurityEvent
| where EventID in (4625, 4624)
| summarize failures = countif(EventID == 4625), successes = countif(EventID == 4624)
    by TargetUserName, IpAddress, bin(TimeGenerated, 15m)
| where failures > 5 and successes > 0
```

**MITRE ATT&CK:**

- **T1110.001** — Brute Force: Password Guessing (the OSINT guesses)
- **T1110.002** — Brute Force: Password Cracking (the checklist)
- **T1110.003** — Brute Force: Password Spraying
- **T1110.004** — Brute Force: Credential Stuffing (the stolen login)
- **T1589.001** — Gather Victim Identity Information: Credentials

**Modern password guidance** (NIST SP 800-63B):

- Length matters more than complexity rules. Long passphrases beat `P@ssw0rd!`-style rules.
- Check new passwords against lists of breached and common passwords.
- Don't force regular password changes unless there's a sign of compromise. Forced changes lead to `Summer2025` → `Autumn2025`.
- Use **MFA**. It stops a stolen or guessed password from being enough on its own.

**Link to Day 1:** Day 1 ended with a hint that `betti_user` got admin access because of a password weakness. This room shows how: a guessable or reused admin password is all an attacker needs to log in and create their own backdoor account.

## Key takeaways

1. **If it's about you, it can be guessed.** Pets, partners, teams and years are on your social media, and in the attacker's wordlist.
2. **Leetspeak doesn't help.** `P@ssword` is `password` to a cracking tool.
3. **Length + randomness = strength.** Four random words beat a short "complex" password.
4. **Reuse turns one breach into many.** Your email password is the most important one to keep unique.
5. **Use a password manager and MFA.** One strong master password, a unique generated password everywhere else, and a second factor on top.

---

*Part of my [Advent of Cyber 2026 write-ups](../README.md) · [LinkedIn](https://www.linkedin.com/in/vimalkanth-veerakumar)*
