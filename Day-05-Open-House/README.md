# Day 5 - Open House

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** Open House  
**Difficulty:** Easy  
**Focus:** OSINT, Web Reconnaissance, PDF Metadata Analysis

## Overview

Day 5 focused on Open Source Intelligence (OSINT) and how publicly available information can be combined to identify individuals and understand an organization's structure.

The investigation involved exploring the Wareville Gazette website, discovering an unlinked directory through robots.txt, and extracting metadata from a PDF document using ExifTool.

## 1. Exploring the Wareville Gazette

I accessed the Wareville Gazette website using the target machine IP provided by TryHackMe.

The Our Team page contained employee names, job titles, and work email addresses.

This demonstrated how publicly available staff information can help attackers identify potential phishing targets.

## 2. Discovering robots.txt

I inspected the website's robots.txt file:

```bash
curl http://MACHINE_IP/robots.txt
```

The response contained:

```text
User-agent: *
Allow: /
Disallow: /archive/
```

The Disallow directive revealed an unlinked directory:

```text
/archive/
```

**Finding:** robots.txt exposed the location of a directory that was not linked from the public website.

## 3. Investigating the Hidden Archive

I accessed the discovered directory:

```bash
curl http://MACHINE_IP/archive/
```

The archive contained contributor information, usernames, staff biographies, and a downloadable annual report.

The PDF was available at:

```text /archive/WarevilleGazetteAnnualReport2025.pdf ``` ent of Cyber 
Day 5 Open House OSINT write-up"
## 4. Downloading the Annual Report
git push origin main

I downloaded the PDF using wget:

```bash
wget http://MACHINE_IP/archive/WarevilleGazetteAnnualReport2025.pdf -O ~/Downloads/report.pdf
```

The download completed successfully with HTTP 200 OK.

## 5. Extracting PDF Metadata with ExifTool

PDF documents can contain metadata that reveals information about their creation, including the author's username.

I inspected the downloaded report:

```bash
exiftool ~/Downloads/report.pdf
```

To retrieve only the Author field:

```bash
exiftool ~/Downloads/report.pdf | grep -i Author
```

**Output:**

```text
Author : jfrostwood
```

**Finding:** The PDF metadata exposed the username `jfrostwood`.

## 6. Identifying the Gazette Staff Member

I matched the extracted username against the contributor information in the hidden archive.

The matching entry was:

| Username | Staff Member |
|---|---|
| jfrostwood | Jamie Frostwood |

This connected the PDF metadata username to a Gazette staff member.

## 7. Room Answers

| Question | Answer |
|---|---|
| What file tells search engines which pages to skip? | `robots.txt` |
| Which username is stored in the report's metadata? | `jfrostwood` |
| Which Gazette staff member does that username belong to? | Jamie Frostwood |

## 8. Key Takeaways

- OSINT involves collecting and analysing publicly available information.
- robots.txt can reveal unlinked website directories.
- robots.txt is not an access-control mechanism.
- PDF metadata can expose usernames and document creation details.
- Reused usernames can help correlate information across public sources.
- Combining publicly available information can make phishing attacks more convincing.

## Tools Used

- Firefox
- cURL
- Wget
- ExifTool
- TryHackMe AttackBox

---

**Room:** Open House  
**Event:** Advent of Cyber 2026 - Day 5  
**Status:** Completed
