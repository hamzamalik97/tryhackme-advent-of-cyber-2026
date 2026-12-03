# TryHackMe Advent of Cyber 2026 – Day 2: Key Under the Mat

**Room:** Key Under the Mat  
**Focus:** Password Security and Authentication  
**Status:** Completed  
**Difficulty:** Beginner  
**Estimated Time:** 30 minutes

## 1. Overview

Day 2 of TryHackMe Advent of Cyber 2026 focuses on password security and the risks associated with weak and reused passwords.

In the Wareville scenario, several elf accounts were compromised because users selected predictable passwords. The investigation highlights how attackers exploit weak credentials and how defenders can improve account security.

## 2. Learning Objectives

- Understand common password weaknesses.
- Identify common password-based attacks.
- Learn how to create strong passwords.
- Understand password managers.
- Understand Multi-Factor Authentication (MFA).

## 3. Common Password Weaknesses

A weak password is one that an attacker can easily guess, crack, or obtain.

Common password mistakes include:

| Weakness | Example | Why It Is Risky |
|---|---|---|
| Simple numeric patterns | 123456 | Easily guessed |
| Dictionary words | password | Commonly tested |
| Personal information | sarah1990 | Can be discovered through public information |
| Keyboard patterns | qwerty | Predictable sequences |
| Common phrases | iloveyou | Frequently found in password lists |
| Password reuse | Same password on multiple websites | One breach can compromise several accounts |

### Common Password Attacks

**1. Brute Force Attack**

An attacker systematically tries possible password combinations until the correct password is found.

**2. Dictionary Attack**

An attacker tests passwords from prepared lists containing common words, phrases, and previously leaked passwords.

**3. Credential Stuffing**

An attacker uses previously stolen username and password combinations to attempt access to other services.

**Important distinction:** Credential stuffing exploits password reuse across different services.

### Keyboard Walk Pattern

A keyboard walk pattern uses predictable sequences of adjacent keyboard keys, such as `qwerty` or `tyuiop`.

These patterns are weak because attackers can include them in password dictionaries.

## 4. Building a Strong Password

A strong password should have three important characteristics:

1. **Length:** Longer passwords generally provide greater resistance to guessing.
2. **Unpredictability:** Use random, unrelated words or characters rather than predictable patterns.
3. **Uniqueness:** Use a different password for every account.

Adding numbers and symbols can provide additional complexity, but predictable substitutions such as `P@ssw0rd!` are not sufficient.

## 5. Password Managers

A password manager is a secure vault that stores passwords and can generate strong, unique passwords for different accounts.

Examples discussed in the room:

- **1Password:** An online password manager that stores passwords in the cloud.
- **KeePass:** A password manager that stores its database locally.

The password used to access the password manager is called the **master password**.

A strong master password is essential because it protects access to the stored credentials.

## 6. Multi-Factor Authentication (MFA)

MFA adds another layer of security by requiring two or more authentication factors.

The three authentication factor categories are:

| Factor | Description | Example |
|---|---|---|
| Something you know | Information you remember | Password or PIN |
| Something you have | A physical or digital possession | Phone, authenticator app, hardware key |
| Something you are | A biometric characteristic | Fingerprint or face recognition |

Even if an attacker steals a password, MFA can prevent access when the attacker cannot provide the additional authentication factor.

## 7. Room Answers and Findings

| Question | Answer |
|---|---|
| Technique that reuses leaked passwords across services | Credential Stuffing |
| Error involving passwords such as qwerty and tyuiop | Keyboard walk pattern |
| Most important password best practice | Length |
| Password you cannot forget when using a password manager | Master password |
| The Break-In challenge flag | `THM{Ch3ckl1st_B34ts_H4ck3rs}` |
| The Stalker's Notebook challenge flag | `THM{Y0ur_P0st5_4r3_Clu35}` |
| The Spare Key challenge flag | `THM{MFA_St0ps_Br34ch3s}` |

## 8. SOC Analyst Relevance

Password security is directly relevant to SOC operations.

SOC analysts should understand:

- Repeated failed login attempts that may indicate password guessing.
- Authentication activity involving potentially compromised accounts.
- Password spraying and credential stuffing indicators.
- Unusual login activity across multiple services.
- MFA adoption and authentication failures.
- Account security policies and password reuse risks.

These concepts help analysts investigate suspicious authentication events and identify possible account compromise.

## 9. Key Takeaways

- Avoid short, common, and predictable passwords.
- Use long, random, and unique passwords.
- Never reuse passwords across services.
- Use a reputable password manager.
- Enable MFA wherever possible.
- Monitor suspicious authentication activity.

## 10. Completion Summary

| Activity | Status |
|---|---|
| Password weaknesses studied | Completed |
| Common password attacks understood | Completed |
| Strong password principles learned | Completed |
| Password managers studied | Completed |
| MFA concepts understood | Completed |
| PassSec challenges completed | Completed |

## 11. References

- TryHackMe: https://tryhackme.com/
- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- NIST Digital Identity Guidelines: https://pages.nist.gov/800-63-4/

---

**Author:** Hamza Malik  
**GitHub:** https://github.com/hamzamalik97  
**Learning Path:** SOC Analyst / Blue Team  
**Event:** TryHackMe Advent of Cyber 2026

*Personal educational notes based on hands-on lab completion. Task descriptions are summarized rather than reproduced verbatim.*
