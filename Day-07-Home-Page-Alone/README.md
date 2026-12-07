# Day 07 - Home (Page) Alone

**Platform:** TryHackMe
**Event:** Advent of Cyber 2026
**Difficulty:** Easy
**Focus:** Web Fundamentals, HTTP, DNS, HTML, CSS, JavaScript

## Overview

Day 7 explores how websites work, how browsers communicate with web servers, and how attackers use malicious websites to collect sensitive information.

## Learning Objectives

- Understand HTML, CSS, and JavaScript.
- Understand DNS resolution.
- Learn HTTP requests and responses.
- Understand HTTP methods and headers.
- Identify suspicious website behaviour.

## Task 1 - Introduction

McSkidy investigates the malicious website used in the phishing campaign against Wareville.

The investigation introduces web fundamentals and how browsers interact with websites.

## Task 2 - How a Web Page Is Made

### HTML

HTML (HyperText Markup Language) defines the structure and content of web pages.

Examples:
- `<h1>` - Heading
- `<p>` - Paragraph
- `<img>` - Image

### CSS

CSS (Cascading Style Sheets) controls the appearance of web pages, including colours, fonts, sizes, and alignment.

### JavaScript

JavaScript adds functionality and interactivity to websites, including animations, pop-ups, and interactive elements.

### The Malicious Website

The fake holiday website was designed to collect confidential information from Wareville employees, including their roles, tools, and installed security software.

## Task 3 - GET Bandits and Their Site

### DNS Resolution

DNS (Domain Name System) translates human-readable domain names into IP addresses.

Malicious domain:

`tbfc-holiday-2026.thm`

Resolved IP address:

`10.10.87.42`

### HTTP and HTTPS

HTTP (Hypertext Transfer Protocol) allows browsers and web servers to communicate.

HTTPS is the secure version of HTTP, encrypting communication between the browser and server.

### HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data to a server |
| DELETE | Delete a resource |

### HTTP Headers

- `Host` - Specifies the requested domain.
- `User-Agent` - Identifies the browser and operating system.
- `Accept` - Specifies acceptable response formats.
- `Content-Type` - Indicates the content type.

### HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 404 | Not Found |

## Challenge Questions and Answers

| # | Question | Answer |
|---|---|---|
| 1 | What language defines web page structure using tags like `<p>`? | HTML |
| 2 | What is the demo website's background hex value? | `#fdf6e3` |
| 3 | What language provides web page animation and interactivity? | JavaScript |
| 4 | What is the IP address of the malicious domain? | `10.10.87.42` |
| 5 | What User-Agent header did the browser provide? | `Mozilla/5.0` |
| 6 | What HTTP status code did the web server return? | `200` |

## Key Concepts Learned

- HTML, CSS, and JavaScript
- DNS resolution
- HTTP and HTTPS
- HTTP methods and headers
- HTTP status codes
- Web application security

## SOC Analyst Takeaway

Understanding DNS resolution, HTTP requests, headers, and status codes helps SOC analysts investigate suspicious web traffic, phishing websites, and potential data exfiltration.

## Completion

**Room:** Home (Page) Alone
**Status:** Completed (100%)
**Platform:** TryHackMe Advent of Cyber 2026
**Day:** 07
