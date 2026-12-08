# Day 7 — Home Page Alone

| | |
|---|---|
| **Event** | [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26), Day 7 |
| **Difficulty** | Easy |
| **Platform** | Browser-based simulation ("How Websites Really Work") |
| **Skills** | HTML, DNS, HTTP requests and responses, analysing a credential-harvesting page |
| **Completed** | 08/12/2026 |

> ⚠️ Answers are redacted. Try the room yourself first.

---

## TL;DR

This room took apart the **fake "TBFC Holiday Gift Portal"**, the page behind the Wareville phishing emails, from three angles:

| View | What it shows | What I learnt |
|------|---------------|---------------|
| **What the victim sees** | A friendly gift-claim page | Looks harmless |
| **What the developer sees** | The HTML source | It's a form that **harvests passwords and reconnaissance data** |
| **What the analyst sees** | The DNS lookup and HTTP traffic | The domain, IP, request and response that would show up in logs |

---

## 1. What the developer sees: the HTML

![Phishing form source](./images/01-phishing-form-code.png)

| Lines | Element | What it does | Why it matters |
|-------|---------|--------------|----------------|
| 1 | `<!DOCTYPE html>` | Tells the browser this is a web page | Basic structure |
| 6–10 | `<style>` | CSS: colours, fonts, layout | Makes the page look like a professional HR portal. Looking legitimate takes a few lines of CSS |
| 17 | `<form method="POST" action="/submit">` | Sends the form data **to the server** | POST sends data in the request body; GET only fetches a page |
| 20 | `value="Sarah"` | Pre-fills the victim's name | Personalisation makes it feel targeted and real |
| 25–26, 31–32 | "Which systems do you use?", "What security tools does your team use?" | Free-text questions | **Reconnaissance**: the attacker learns the systems to target and the defences to avoid |
| **28–29** | `<input type="password">` asking for "your current system password" | **The credential harvest** | A real HR form never asks for your system password. This field should have stopped everyone |
| 35 | `<button type="submit">Claim My Gift</button>` | Triggers the POST | One click sends everything to the attacker |

**Why reading the source helps:** the rendered page shows a gift. The source shows exactly **what's collected and where it goes** (`action="/submit"`). In a phishing investigation, that tells you what the victim may have given away.

**Alternatives:** browser *View Page Source* (`Ctrl+U`), DevTools (`F12`, the Elements and Network tabs), `curl -s <url>` from a terminal (safer, because nothing runs), or urlscan.io, which renders a suspicious page safely and records its requests.

## 2. What the analyst sees: DNS and HTTP

![DNS lookup and HTTP request/response](./images/02-dns-and-http-request.png)

### DNS: name → address

| Step | What happens |
|------|--------------|
| 1 | The browser asks the DNS resolver for the address of `tbfc-holiday-2026.thm` |
| 2 | The resolver replies with **`10.10.87.42`** |
| 3 | The browser connects to that IP and requests the page |

**Why it matters:** DNS logs record **who looked up which domain, and when**. When a phishing domain is identified, searching DNS logs is the quickest way to find every machine that tried to visit it.

### The HTTP request (browser → server)

```http
GET /confirm HTTP/1.1
Host: tbfc-holiday-2026.thm
User-Agent: Mozilla/5.0
Accept: text/html
```

| Header | Meaning |
|--------|---------|
| `GET /confirm` | Method and path: fetch the confirm page |
| `Host` | The domain requested. One IP can host many sites, so this says which one |
| `User-Agent` | Identifies the browser. Useful in logs, but **easy to fake** |
| `Accept` | Content types the browser will take |

### The HTTP response (server → browser)

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1842
Set-Cookie: session=abc123; HttpOnly
```

| Header | Meaning |
|--------|---------|
| `200 OK` | Success. Other common codes: 301/302 (redirect), 403 (forbidden), 404 (not found), 500 (server error) |
| `Content-Type` / `Content-Length` | What's being sent, and its size |
| `Set-Cookie ... HttpOnly` | Stores a session cookie. `HttpOnly` stops JavaScript reading it, which protects it from cross-site scripting (XSS). The `Secure` and `SameSite` flags are also worth checking |

**Note:** the page loaded over **`https://`**. HTTPS only means the connection is **encrypted**, not that the site is **trustworthy**. Phishing sites use HTTPS too, and the padlock says nothing about who runs the site.

**Tools to see this yourself:** the DevTools Network tab, `curl -v <url>` (shows request and response headers), `nslookup` / `dig` (DNS lookups), Burp Suite (intercepts and edits traffic), and Wireshark (packet capture).

---

## Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | What is the IP address of the malicious `tbfc-holiday-2026.thm` domain? | `REDACTED` |
| 2 | What User-Agent header did the browser provide? | `REDACTED` |
| 3 | And what status code did the web server return? | `REDACTED` |

## Defender's view (SOC angle)

This is the traffic that becomes evidence. If a user reports the holiday email, here's how each log source helps:

| Log source | What to search for | What it tells you |
|------------|--------------------|-------------------|
| **DNS logs** | Lookups of `tbfc-holiday-2026.thm` | Which hosts tried to visit the phishing site |
| **Proxy / firewall logs** | Connections to `10.10.87.42` | Who actually reached the server |
| **Proxy logs** | A **`POST /submit`** to that domain | Who **submitted the form**, so whose password is compromised |
| **Identity / sign-in logs** | Logins for those users from unusual IPs after the POST | Whether the stolen credentials have been used |

**The key difference:** a **GET** means a user *visited* the page. A **POST** means they *submitted data*. Users who sent a POST need an immediate password reset, session revocation and a check of recent sign-ins.

**Example (Splunk, proxy logs):**

```spl
index=proxy (url="*tbfc-holiday-2026*" OR dest_ip="10.10.87.42")
| stats count values(http_method) AS methods BY src_ip, user
| where isnotnull(mvfind(methods, "POST"))
```

**Response:** block the domain and IP at DNS and the proxy, reset credentials for anyone who submitted the form, and add the indicators (domain, IP, URL path) to the incident's IOC list.

**MITRE ATT&CK:**

- **T1566.002** — Phishing: Spearphishing Link (the email that led here)
- **T1598.003** — Phishing for Information: Spearphishing Link (the "which systems / which security tools" questions)
- **T1056.003** — Input Capture: Web Portal Capture (the fake portal collecting passwords)

## Key takeaways

1. **The page you see isn't the whole story.** The source shows what's collected and where it's sent.
2. **No legitimate form asks for your system password.**
3. **HTTPS means encrypted, not safe.**
4. **GET vs POST matters in an investigation:** visiting vs giving data away.
5. **DNS and proxy logs turn a phishing report into a list of affected users.**

---

*Part of my [Advent of Cyber 2026 write-ups](../README.md) · [LinkedIn](https://www.linkedin.com/in/vimalkanth-veerakumar)*
