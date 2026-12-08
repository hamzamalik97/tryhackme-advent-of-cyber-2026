# Day 08 - Behind Every Door

**Platform:** TryHackMe
**Event:** Advent of Cyber 2026
**Difficulty:** Easy
**Focus:** Directory Brute-Forcing, Web Enumeration, Gobuster, Exposed Configuration Files

## Overview

Day 8 covers directory brute-forcing and exposed configuration file discovery on The Wareville Gazette website using Gobuster.

## Learning Objectives

- Understand unlinked web directories and exposed files.
- Differentiate between dictionary attacks and pure brute-force attacks.
- Use gobuster for directory and file extension enumeration (-x env).
- Interpret HTTP status codes (200, 301, 403).

## Tools Used

- Gobuster (gobuster)
- cURL (curl)
- Wordlist: /usr/share/wordlists/dirb/common.txt

## Task Walkthrough & Commands

### 1. Hidden Admin Panel Discovery
```bash
gobuster dir -u [http://10.48.166.19](http://10.48.166.19) -w /usr/share/wordlists/dirb/common.txt
```
- Found `/admin` (Status: 301).

### 2. Exposed .env File Discovery
```bash
gobuster dir -u [http://10.48.166.19](http://10.48.166.19) -w /usr/share/wordlists/dirb/common.txt -x env
curl -s [http://10.48.166.19/config.env](http://10.48.166.19/config.env)
```
- Found `/config.env` (Status: 200) containing `CMS_USERNAME=admin` and `CMS_PASSWORD=Gazette2026!`.

### 3. Admin Dashboard Login
- Logged into `http://10.48.166.19/admin/` with `admin` / `Gazette2026!` to retrieve the flag.

## Challenge Questions and Answers

| # | Question | Answer |
|---|---|---|
| 1 | What do we call it when a tool automatically tries thousands of possible folder or file names on a website to find ones the developer did not link publicly? | `directory brute-forcing` |
| 2 | What is the path of the hidden admin panel that Gobuster discovered? | `admin` |
| 3 | What is the admin password disclosed in the config.env file? | `Gazette2026!` |
| 4 | What is the flag value after logging in to the admin panel dashboard? | `THM{WEBSITE_HACKED001}` |

## SOC Analyst Takeaway

Directory brute-forcing generates rapid HTTP GET spikes with high 404 ratios and probes for sensitive extensions (.env, .bak), which SOC analysts can detect in web server access logs and WAF alerts.

## Completion

**Room:** Behind Every Door  
**Status:** Completed (100%)  
**Platform:** TryHackMe Advent of Cyber 2026  
**Day:** 08
