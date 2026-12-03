# TryHackMe Advent of Cyber 2026 – Day 3: Gone Phishing

**Room:** Gone Phishing  
**Focus:** Phishing Detection and Email Security  
**Status:** Completed  
**Difficulty:** Beginner  
**Estimated Time:** 30 minutes

## 1. Overview

Day 3 of TryHackMe Advent of Cyber 2026 focuses on phishing attacks and how attackers manipulate people into revealing information or performing unsafe actions.

In the Wareville scenario, attackers send a convincing email offering employees a fully paid December holiday. Most residents trust the message and leave town, while McSkidy recognizes the threat.

The room demonstrates that phishing does not necessarily involve exploiting software vulnerabilities. Instead, it often targets human judgment through social engineering.

## 2. Learning Objectives

- Understand phishing and social engineering.
- Identify psychological techniques used in phishing campaigns.
- Recognize suspicious email characteristics.
- Inspect sender addresses and destination URLs.
- Understand how to report suspicious emails safely.
- Practice phishing detection through a simulated inbox.

## 3. What Is Phishing?

Phishing is a type of cyberattack in which an attacker sends deceptive electronic communications, commonly emails, to manipulate victims into performing actions such as:

- Clicking malicious links.
- Providing login credentials.
- Opening malicious attachments.
- Approving fraudulent payments.
- Sharing sensitive information.

Phishing is a form of **social engineering** because it exploits human trust and decision-making rather than directly attacking software.

## 4. Why Phishing Works

The room explains three major psychological persuasion techniques:

| Technique | Description |
|---|---|
| Authority | Pretending to represent an employer, manager, or trusted organization |
| Tempting Offer | Offering something attractive, such as a prize or financial reward |
| Urgency | Creating time pressure to prevent careful decision-making |

Artificial intelligence can also help attackers create convincing, personalized phishing emails with fewer spelling and grammar mistakes.

**Important:** Professional writing and correct grammar do not prove that an email is legitimate.

## 5. Five Major Phishing Red Flags

### 1. Sender Address vs Display Name

An email display name can be chosen by the sender. Always inspect the actual email address rather than trusting the friendly name.

### 2. Lookalike Domains

Attackers register domains that resemble legitimate websites.

Example:

- Legitimate: `wareville.thm`
- Suspicious: `wareviIle.thm`

The second example uses a capital I instead of a lowercase l.

### 3. Masked Links

The visible text of a hyperlink may differ from its actual destination.

Always inspect the destination before opening a link.

### 4. Urgency and Pressure

Messages demanding immediate action may be designed to prevent users from thinking carefully.

### 5. Generic Greetings

Greetings such as "Dear Customer" can indicate that the same message was sent to many recipients.

However, a personalized greeting does not guarantee that an email is legitimate.

## 6. Safe Email Investigation Practices

Before trusting an unexpected email:

1. Expand the sender details and inspect the real email address.
2. Check the sender's domain for spelling differences.
3. Hover over links on desktop to preview their destinations.
4. Avoid opening suspicious links or attachments.
5. Evaluate the greeting, offer, and urgency.
6. Verify unexpected requests through a trusted second channel.
7. Report suspicious emails instead of interacting with them.

**Important security habit:** Verify the source, verify the destination, and then verify the request.

Even when the sender address appears genuine, the sender's mailbox may have been compromised. Unexpected requests should still be confirmed through a separate trusted channel.

## 7. Practical Exercise: Wareville Inbox

The room provides a simulated email inbox where messages must be classified as legitimate or phishing.

The investigation involves checking:

- Actual sender addresses.
- Link destinations.
- Lookalike domains.
- Unexpected offers.
- Urgent requests.
- Generic greetings.

The inbox provides feedback after each decision and awards a completion flag after reaching the required pass threshold.

## 8. Room Answers and Findings

| Question | Answer |
|---|---|
| General attack category used by phishing | Social engineering |
| Persuasion technique involving time pressure | Urgency |
| Phishing targets ______ rather than machines | People |
| Desktop action to preview a link destination | Hover |
| Deceptive domain using similar-looking characters | Lookalike domain |
| Trusted route used to verify an unexpected request | Second channel |
| Wareville inbox completion flag | `THM{wareville_mcskidy_last_line_of_defense}` |

## 9. SOC Analyst Relevance

Phishing analysis is an important responsibility in Security Operations Centers.

SOC analysts may investigate:

- Suspicious sender addresses and domains.
- Malicious URLs and URL redirection.
- Email spoofing and impersonation.
- Credential harvesting attempts.
- Phishing attachments.
- User-reported suspicious emails.
- Potentially compromised email accounts.

A typical investigation involves collecting email evidence, inspecting sender information, examining URLs safely, determining the threat level, and escalating or reporting confirmed phishing activity.

## 10. Key Takeaways

- Phishing is a form of social engineering.
- Attackers exploit authority, tempting offers, and urgency.
- Never trust an email based only on its display name.
- Inspect actual sender addresses and link destinations.
- Lookalike domains can imitate legitimate organizations.
- Verify unexpected requests through a trusted second channel.
- Report suspicious emails before clicking.

## 11. Completion Summary

| Activity | Status |
|---|---|
| Phishing concepts studied | Completed |
| Social engineering techniques understood | Completed |
| Five phishing red flags studied | Completed |
| Sender and link inspection practiced | Completed |
| Wareville inbox exercise completed | Completed |
| Completion flag obtained | Completed |

## 12. References

- TryHackMe: https://tryhackme.com/
- OWASP Phishing Guidance: https://owasp.org/
- CISA – Recognize and Report Phishing: https://www.cisa.gov/secure-our-world/recognize-and-report-phishing

---

**Author:** Hamza Malik  
**GitHub:** https://github.com/hamzamalik97  
**Learning Path:** SOC Analyst / Blue Team  
**Event:** TryHackMe Advent of Cyber 2026

*Personal educational notes based on hands-on lab completion. Task descriptions are summarized rather than reproduced verbatim.*
