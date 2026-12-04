# TryHackMe Advent of Cyber 2026 – Day 4: /home Alone

**Room:** /home Alone
**Focus:** Linux Command-Line Interface (CLI)
**Status:** Completed
**Difficulty:** Beginner
**Estimated Time:** 30 minutes

## 1. Overview

Day 4 introduces the Linux command line through a practical investigation of an old server named ECTO1-WEB.

In the scenario, McSkidy regains access to an abandoned machine and investigates its identity, operating system, uptime, resources, running services, and web server directory.

The investigation eventually leads to a Bash script containing a hidden secret.

## 2. Learning Objectives

- Navigate the Linux filesystem using CLI commands.
- Identify the current user and hostname.
- Inspect Linux distribution and system uptime.
- Monitor RAM and disk utilization.
- Check systemd services and Apache status.
- Read files and inspect Bash scripts.
- Understand command pipes and basic shell scripting.

## 3. Linux Navigation and Enumeration

The first step in a Linux investigation is understanding the current environment.

| Command | Purpose |
|---|---|
| `pwd` | Print the current working directory |
| `ls` | List directory contents |
| `ls -l` | Display detailed file information |
| `ls -a` | Include hidden files |
| `cd` | Change the current directory |
| `whoami` | Identify the current user |
| `hostname` | Display the machine hostname |

### Lab Findings

| Check | Result |
|---|---|
| Current user | `mcskidy` |
| Hostname | `ECTO1-WEB` |
| Home directory | `/home/mcskidy` |
| Initial file | `notes.txt` |

These commands are useful during initial host enumeration and incident response.

## 4. Reading Files and Understanding System History

The `cat` command displays file contents directly in the terminal.

```bash
cat notes.txt
```

For longer files, `less` provides an interactive way to navigate the output.

The notes file revealed that ECTO1 was an earlier development project that had been left running.

### Important Commands

| Command | Purpose |
|---|---|
| `cat file.txt` | Display file contents |
| `less file.txt` | Read a file interactively |
| `head file.txt` | Display the beginning of a file |
| `tail file.txt` | Display the end of a file |

## 5. System Information and Health Checks

Linux provides several commands for identifying system configuration and health.

### Operating System

```bash
lsb_release -a
```

**Finding:** Ubuntu 24.04.4 LTS (Noble).

### System Uptime

```bash
uptime -p
```

**Finding:** The machine reported an uptime of 397 days, 16 hours, and 51 minutes.

### Memory Usage

```bash
free -h
```

This command displays RAM and swap utilization in human-readable units.

### Disk Usage

```bash
df -h
```

**Finding:** The root filesystem was using approximately 88% of its available disk space.

### Why These Checks Matter

- High disk utilization can affect application availability.
- Memory pressure can impact system performance.
- Long-running systems may require maintenance and patching.
- Uptime provides useful context during system investigations.

## 6. Investigating System Services

The `systemctl` command is used to inspect and manage services through systemd.

```bash
systemctl status
```

The system reported a degraded state with one failed unit.

To inspect the Apache web server:

```bash
systemctl status apache2
```

**Finding:** Apache was active and running.

The service had remained running for approximately 376 days according to its status output.

A SOC analyst can use service status information to identify unexpected services, failed components, and potentially suspicious processes.

## 7. Apache Web Server Investigation

The investigation moved into the Apache web server directory.

```bash
cd /var/www/
ls
cd ecto1
ls
```

The directory contained:

| File | Purpose |
|---|---|
| `call-ecto1.sh` | Bash script |
| `index.html` | Web page |
| `quotes.txt` | Text data file |

The presence of a shell script in a web application directory provided another investigation lead.

## 8. Understanding Bash Scripts and Pipes

A Bash script contains commands that a shell executes in sequence.

The `.sh` extension is commonly used for shell scripts.

The room used a pipe to send the output of one command into another:

```bash
cat call-ecto1.sh | less
```

### How Pipes Work

The pipe character `|` connects commands.

The output from the first command becomes the input to the next command.

For example:

```bash
cat file.txt | less
```

This displays file contents in an interactive viewer.

Press `q` to exit `less`.

### Important Concepts

- Bash scripts automate command execution.
- File permissions determine whether a script can be executed.
- Pipes help combine commands into investigation workflows.
- Reading a script helps an analyst understand what it does before executing it.

## 9. Room Answer and Final Finding

| Question | Answer |
|---|---|
| Secret revealed in the script file | `THM{m3rry_chr1stm4s_mcsk1dy}` |

The secret was obtained by inspecting the `call-ecto1.sh` script during the lab.

## 10. SOC Analyst Relevance

Linux command-line knowledge is valuable for SOC analysts who investigate Linux servers and security incidents.

Common investigation activities include:

- Identifying the logged-in user and hostname.
- Reviewing system uptime and operating system information.
- Checking memory and disk utilization.
- Investigating active and failed services.
- Inspecting web server directories.
- Reading shell scripts before execution.
- Identifying unexpected files and processes.

These basic commands provide useful initial context during host-based investigations.

## 11. Key Takeaways

- `pwd`, `ls`, and `cd` are essential filesystem navigation commands.
- `whoami` and `hostname` identify the user and machine.
- `uptime` provides information about system availability.
- `free -h` and `df -h` help monitor system resources.
- `systemctl` is useful for service investigation.
- Apache web server files are commonly stored under `/var/www/`.
- Bash scripts can contain important application logic.
- Pipes connect commands and support efficient CLI workflows.
- Always inspect unfamiliar scripts before executing them.

## 12. Completion Summary

| Activity | Status |
|---|---|
| Linux filesystem navigation | Completed |
| User and hostname identification | Completed |
| Operating system enumeration | Completed |
| Uptime and resource checks | Completed |
| Systemd and Apache investigation | Completed |
| Bash script inspection | Completed |
| Final secret obtained | Completed |

## 13. References

- TryHackMe room: https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg
- Linux manual pages: https://man7.org/linux/man-pages/
- Ubuntu documentation: https://documentation.ubuntu.com/

---

**Author:** Hamza Malik
**GitHub:** https://github.com/hamzamalik97
**Learning Path:** SOC Analyst / Blue Team
**Event:** TryHackMe Advent of Cyber 2026

*Personal educational notes based on hands-on lab completion. Task descriptions are summarized rather than reproduced verbatim.*
