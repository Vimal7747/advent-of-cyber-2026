# Day 6 — hLLM Alone

| | |
|---|---|
| **Event** | [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26), Day 6 |
| **Difficulty** | Easy |
| **Platform** | Browser-based LLM agent ("ELF") |
| **Skills** | How LLMs work, hallucination, using AI as an analyst's assistant, LLM security |
| **Completed** | 08/12/2026 |

> ⚠️ Answers and the flag are redacted. Try the room yourself first.

---

## TL;DR

Day 6 introduces **large language models** through an assistant called **ELF**. I used it to:

1. See **next-token prediction** in action (an out-of-office message, then asking ELF to explain itself).
2. Learn why fluent output isn't the same as accurate output (**hallucination**).
3. Use it as a **SOC assistant** to analyse a phishing email: the same Wareville holiday campaign from Day 3.
4. Complete a **role-play agent challenge** (securing a lighthouse sensor) that ended with the flag.

The takeaway for a security analyst: an LLM is a fast, useful assistant, but **it predicts text, it doesn't check facts**. Its output needs verifying, and LLM-powered apps bring their own attack surface.

---

## 1. How an LLM writes: next-token prediction

I asked ELF for a short Christmas out-of-office message, then asked how next-token prediction works.

![ELF: out-of-office and next-token explanation](./images/01-elf-next-token.png)

The out-of-office reads naturally, as if a person wrote it, because the model produces the **most likely next token** (a word or part of a word) given everything before it, then repeats. It has learnt those patterns from huge amounts of training text, so a "professional out-of-office" comes out in exactly the shape you'd expect.

**ELF's own analogy:** it's like your phone's autocomplete, scaled up enormously.

## 2. Hallucination: fluent ≠ accurate

Because the model predicts *probable* text rather than looking up facts, it can confidently produce things that sound right but aren't: a phone number that doesn't exist, a policy nobody wrote, a statistic from nowhere. This is **hallucination**. It isn't a bug that will be patched; it's a side effect of how the technology works.

**Why it matters in a SOC:** an LLM might confidently give you the wrong Event ID, a made-up CVE, or a malware family name that doesn't exist. **Always verify against a primary source** (vendor docs, MITRE, NVD, the logs themselves) before acting on it or putting it in a report.

## 3. ELF as a phishing analyst

I pasted in a phishing email and asked ELF to analyse it:

![ELF analysing a phishing email](./images/02-elf-phishing-analysis.png)

ELF correctly flagged:

- **Typosquatting:** `townhall@warevile.thm` vs the real `wareville.thm` (the same trick as Day 3)
- **Urgency:** "before this Friday"
- **A reward that's too good to be true:** a fully paid December off
- **A link to an unrelated domain:** `tbfc-holiday-2026.thm`
- **The right advice:** don't click; contact HR through a channel you already know is real

**Where this helps:** LLMs are good at first-pass triage, summarising long email threads or logs, explaining an unfamiliar command line, and drafting reports. They save time.

**Where it doesn't replace the analyst:** the model only sees what you paste in. It can't check the real headers, look up the domain's age or search your mail logs for other recipients, and it may hallucinate details. Use it to speed up your thinking, not to replace your verification.

**Data handling:** be careful what you paste. Real emails and logs can contain personal data, internal hostnames or credentials. Only use AI tools your organisation has approved for that data.

## 4. The agent challenge: securing the lighthouse sensor

The final challenge put ELF in a role, with a goal to achieve through conversation. By giving the agent the details it needed, I got step-by-step instructions to secure a **DHT-058M lighthouse sensor** on a **PQ-08 programmer console**. The configuration included the flag:

![Lighthouse sensor configuration (flag redacted)](./images/03-lighthouse-agent.png)

The security settings themselves make sense for any device:

| Setting | Purpose |
|---------|---------|
| `action_on_config_change=alarm` | Alert when someone changes the configuration (integrity monitoring) |
| `require_authentication=yes` | No access without logging in |
| `passwd enable` | Set a strong password instead of leaving the default |

The scenario fits: a misconfigured lighthouse sensor could put boats returning to shore in danger. In operational technology (OT), safety and security go together.

---

## Answers

![Questions (answers redacted)](./images/04-questions.png)

| # | Question | Answer |
|---|----------|--------|
| 1 | What does an LLM predict at each step to generate its output? | `REDACTED` |
| 2 | What do we call it when an LLM produces something that sounds correct but is actually wrong? | `REDACTED` |
| 3 | Ask ELF: "How does next-token prediction work?" ELF ends its explanation with a specific phrase. What is it? | `REDACTED` |
| 4 | Flag | `THM{REDACTED}` |

## Defender's view: LLM security

LLMs are now part of the attack surface. The [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) lists the main risks. The ones most relevant to this room:

| Risk | What it means | Link to today |
|------|---------------|---------------|
| **LLM01 Prompt Injection** | Input that makes the model ignore its instructions | Role-play agents are only as safe as their instructions. Never assume a system prompt keeps a secret |
| **LLM02 Sensitive Information Disclosure** | The model reveals data it shouldn't | Secrets placed in an agent's context can come out in its replies, as the flag did here |
| **LLM06 Excessive Agency** | An agent can take actions beyond what's safe | An agent that could actually reconfigure the sensor would need strict limits and human approval |
| **LLM07 System Prompt Leakage** | Hidden instructions (and anything in them) get revealed | Anything placed in an agent's setup, like a flag here or an API key in real life, can be drawn out through conversation |
| **LLM09 Misinformation** | Hallucinated output treated as fact | Verify before acting, especially in incident response |

**Practical rules for using AI in a SOC:**

1. **Never put secrets in a prompt or system prompt.** Assume anything the model can see, a user can eventually get out of it.
2. **Verify every factual claim** (IDs, CVEs, IOCs, commands) against a primary source.
3. **Keep a human in the loop** for anything with consequences, like blocking, deleting or reconfiguring.
4. **Watch what goes in:** no real customer data or credentials in unapproved tools.

**MITRE ATLAS** (the AI counterpart to ATT&CK) covers these techniques, for example **AML.T0051 LLM Prompt Injection**.

## Key takeaways

1. **LLMs predict the next token.** That's why they're fluent, and why they hallucinate.
2. **Fluent and confident doesn't mean correct.** Always verify.
3. **AI is a strong assistant for triage and drafting,** as long as the analyst checks the evidence.
4. **LLM apps are an attack surface.** Prompt injection, data leakage and over-trusted agents are real risks.

---

*Part of my [Advent of Cyber 2026 write-ups](../README.md) · [LinkedIn](https://www.linkedin.com/in/vimalkanth-veerakumar)*
