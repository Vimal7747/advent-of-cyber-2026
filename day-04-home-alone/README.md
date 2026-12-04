# Day 4 — Home Alone

| | |
|---|---|
| **Room** | [Home Alone](https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg) |
| **Event** | [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26), Day 4 |
| **Difficulty** | Easy |
| **Platform** | Linux web server (`ECTO1-WEB`) over SSH |
| **Skills** | Linux command line, host reconnaissance, reading scripts |
| **Completed** | 04/12/2026 |

> ⚠️ Answers and the flag are redacted. Try the room yourself first.

---

## TL;DR

McSkidy logs back in to an old web server, `ECTO1-WEB`, with her old credentials. I worked through the same recon sequence an analyst uses on any unfamiliar machine: **where am I → who am I → what is this box → what's running → what's interesting**. That led me to the Apache web root and a script, `call-ecto1.sh`, with a secret **hardcoded in its source**. Along the way, the process tree showed that `systemctl` had been **replaced by a fake script** that rewrites its own output.

## 1. Recon: the commands I ran

| Step | Command | What it tells you | Why it matters |
|------|---------|-------------------|----------------|
| Where am I? | `pwd`, `ls` | Current directory and its contents | Get your bearings before touching anything |
| Clues | `cat notes.txt` | Reads a text file | Notes left on a box often contain hints or credentials |
| Who am I? | `whoami` | Current user (`mcskidy`) | Your access depends on it |
| Uptime | `uptime -p` | Time since the last reboot | A recent reboot can mean a crash, a patch or an attacker's install |
| OS | `lsb_release -a` | Distribution and version | Tells you which commands and vulnerabilities apply |
| Resources | `free -h`, `df -h` | Memory and disk use (`-h` = human-readable) | Cryptominers eat memory and CPU; a full disk can mean bloated logs or staged data |
| Services | `systemctl status`, `systemctl status apache2` | What's running, as a tree | Shows what the machine is **for** (a web server) and anything that doesn't belong |
| Web root | `cd /var/www/ecto1` | Apache's website files | Where sites live, and where attackers drop web shells |
| Read code | `cat call-ecto1.sh \| less` | Reads a script page by page | Always read a script before running it |

**Alternatives:** `hostnamectl` (OS and hostname in one), `cat /etc/os-release` (where `lsb_release` isn't installed), `ps auxf` (processes as a tree), `ss -tulpn` (listening ports), `top`/`htop` (live resource use).

**Pager tip:** `systemctl` and `less` open long output in a pager. `q` quits, `/word` searches, and `--no-pager` (or `| cat`) skips the pager completely.

## 2. Finding: a fake `systemctl`

The service tree from `systemctl status` showed something odd in my own session:

![Process tree](./images/01-process-tree.png)

```text
1455 /bin/bash /usr/local/bin/systemctl status
1461 /bin/bash /usr/local/bin/systemctl status
1462 /usr/bin/systemctl status --no-pager
1463 sed -E "s/^([[:space:]]*Since:[[:space:]]*).*/\\1Sun 2025-11-02 20:07:44 UTC; 396 days ago/"
```

- `systemctl` was being run from **`/usr/local/bin/systemctl`**, a **bash script**, not the real binary in `/usr/bin`.
- The script calls the real `systemctl` and then uses **`sed` to rewrite the "Since:" line** with a hard-coded date, so the output shows whatever start date the script's author wants.
- It works because `/usr/local/bin` comes **before** `/usr/bin` in `$PATH`, so the fake is found first.

**Why this matters:** replacing a trusted system tool with a wrapper that edits its output is a classic way to **hide activity** from an admin. Rootkits do the same with `ps`, `ls` and `netstat`. The service tree also listed an unfamiliar **`badr.service`** running from `/etc/badr/`, which is worth noting for later days.

**How to check a command is the real one:**

```bash
type -a systemctl          # every match on $PATH, in order
which -a systemctl
echo $PATH                 # search order
file /usr/local/bin/systemctl   # "Bourne-Again shell script" vs "ELF 64-bit executable"
/usr/bin/systemctl status  # call the real binary by its full path
```

## 3. Finding: a secret in the source

`/var/www/ecto1/call-ecto1.sh` is a **dual CLI/CGI script**: it runs in the terminal **and** Apache serves it as a web page. It lowercases the input (`${input,,}`) and matches it against regex patterns in priority order:

| Priority | Trigger words | Response |
|----------|---------------|----------|
| 1 | `secret`, `code`, `password`, `christmas`, `xmas`, `santa`, `holiday`, `winter` | **The flag** |
| 2 | `general`, `kenobi`, `star wars` | Random Star Wars quote |
| 3 | `eliza`, `techno` | "That name sounds familiar." |
| 4 | `mcskidy` | Welcome-back message |
| 5 | `date`, `time`, `year`, `today` | The current date |
| 6 | `hi`, `hey`, `hello` | Greeting |

![call-ecto1.sh (flag redacted)](./images/02-call-ecto1-script.png)

**Why reading the code beat guessing:** I could have found the trigger words by trial and error. Reading the source showed **every branch at once**, in seconds.

**The security lesson:**

- **Hardcoded secrets:** the flag sits in plain text in a web-served script. In real life that's an API key or a password, and anyone who can read the file has it (CWE-798). Secrets belong in environment variables or a secrets manager, never in source code.
- **Bash CGI + web input = risk:** bash scripts handling web requests are a classic source of command injection. Shellshock (CVE-2014-6271) hit exactly this kind of setup. This script only *matches* input and never executes it, which keeps it safe.

**Faster alternative:** `grep -rn "THM{" /var/www/` searches a whole directory for a pattern and prints the file and line number.

## Defender's view (SOC angle)

| What I saw | What a defender would check | ATT&CK |
|------------|-----------------------------|--------|
| Fake `systemctl` in `/usr/local/bin` | File integrity monitoring (AIDE, Wazuh, `debsums -c` / `rpm -Va` to verify package files); alert on new executables in `$PATH` directories | **T1036.005** Masquerading: Match Legitimate Name or Location · **T1564** Hide Artifacts |
| Output edited to hide dates | Compare `uptime`, `/proc` and logs against the tool's output; never trust a single source on a suspect box | **T1562** Impair Defenses |
| Secret in a web-served script | Secret scanning (gitleaks, trufflehog); review the web root for credentials | **T1552.001** Unsecured Credentials: Credentials in Files |
| Unknown service (`badr.service`) | `systemctl list-unit-files --state=enabled`, then check each unit's path and creation date | **T1543.002** Create or Modify System Process: Systemd Service |

**Incident response tip:** on a machine you suspect, use trusted binaries (a static toolkit or the full path, e.g. `/usr/bin/ls`) and compare several sources, because the attacker may control what normal commands show you.

## Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Flag | `THM{REDACTED}` |

## Key takeaways

1. **Recon in order:** where am I → who am I → what is this box → what's running → what's interesting.
2. **Read the code.** It's faster and more complete than guessing.
3. **Never hardcode secrets,** especially in files a web server can serve.
4. **Don't trust a tool's output on a compromised machine.** Check *which* binary ran (`type -a`) and compare against other sources.

---

*Part of my [Advent of Cyber 2026 write-ups](../README.md) · [LinkedIn](https://www.linkedin.com/in/vimalkanth-veerakumar)*
