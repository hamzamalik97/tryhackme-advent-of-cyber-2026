# Day 01 – Who's Home?

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/Day-01-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge">
</p>

## Room Information

| Detail | Information |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 01 |
| Room | Who's Home? |
| Duration | 30 minutes |
| Completion | 100% |

## 1. Overview

The first Advent of Cyber challenge focuses on identifying unauthorized user accounts on a workstation in Wareville.

The investigation involves examining local user accounts, administrator privileges, account creation events, successful login events, and employee information.

The lab uses ElfOS, an operating system designed to behave similarly to Microsoft Windows.

## 2. Learning Objectives

- Understand the role of an operating system.
- Understand Windows user accounts and account privileges.
- Differentiate standard users from administrators.
- Understand Windows security groups.
- Use Local Users and Groups.
- Investigate Windows Security logs using Event Viewer.
- Identify suspicious account creation and login activity.
- Disable an unauthorized user account.

## 3. Tasks and Learning Notes

### Task 1 – Welcome to AoC 2026!

Introduction to the Advent of Cyber 2026 event, its objectives, and the cybersecurity challenges included in the event.

**Key concept:** Hands-on cybersecurity learning through beginner-friendly challenges.

### Task 2 – How to Use TryHackMe

Learned how to use the TryHackMe connection card and access practical lab environments.

Topics covered:

- AttackBox deployment.
- Virtual machine deployment.
- Split-screen lab access.
- Direct access to lab machines.
- Optional RDP, SSH, and VNC connections.
- OpenVPN connectivity.

**Key takeaway:** TryHackMe provides different ways to access and interact with practical lab environments.

### Task 3 – Join Our Community

Explored the TryHackMe community and its learning resources.

Topics included:

- Discord community.
- Social media platforms.
- Community discussions.
- Cybersecurity learning opportunities.

### Task 4 – Setting the Scene

#### Operating Systems

An operating system (OS) is the software layer between computer hardware and users or applications.

It manages hardware resources and provides an environment for applications to operate.

Examples:

- Microsoft Windows
- Linux
- macOS

**Answer recorded:** Operating system.

#### User Account Fundamentals

A user account represents an identity on a computer.

It generally includes:

- Username
- Password
- User-specific files
- Personal settings
- Access permissions

#### Types of Windows Accounts

**Standard User**

- Can run applications.
- Can manage personal files.
- Has limited system privileges.
- Cannot normally make administrative system changes.

**Administrator**

- Can install software.
- Can modify system settings.
- Can create and manage user accounts.
- Can change security configurations.

#### Windows Security Groups

Windows uses groups to organize account permissions.

Important groups:

- Users
- Administrators

The Administrators group provides elevated administrative privileges on the local machine.

#### Investigation Tools

**Local Users and Groups**

Used to:

- View local accounts.
- Inspect account properties.
- Review group membership.
- Disable accounts.

**Event Viewer**

Used to review recorded operating system events, including authentication and account management activity.

#### Important Questions and Answers

| Topic | Answer |
|---|---|
| Group with full administrative control | Administrators |
| Tool used to review system events | Event Viewer |
| Event ID for successful login | 4624 |

### Task 5 – Keys to the Workshop

#### User Account Management

Reviewed how Windows manages account identities and access permissions.

Important concepts:

- Standard user privileges.
- Administrator privileges.
- Built-in Administrator and Guest accounts.
- Group membership.
- Account disabling.

#### Important Windows Security Event IDs

| Event ID | Description |
|---|---|
| 4720 | A user account was created |
| 4624 | An account successfully logged on |

These events are useful when investigating suspicious account activity.

**Security note:** Account creation and successful authentication events should be reviewed together when investigating potentially unauthorized access.

### Task 6 – The Uninvited Guest

#### Investigation Scenario

The objective was to identify an unauthorized account on the Wareville workstation.

The investigation followed six practical stages.

#### Step 1: Review Local Accounts

1. Open Local Users and Groups.
2. Navigate to Users.
3. Review the available local accounts.
4. Identify unfamiliar or suspicious accounts.

**Purpose:** Establish an inventory of user accounts.

#### Step 2: Review Administrator Membership

1. Navigate to Groups.
2. Open Administrators.
3. Review the members.

**Purpose:** Identify accounts with elevated privileges.

#### Step 3: Investigate Account Creation Events

1. Open Event Viewer.
2. Select the Security log.
3. Select Filter Current Log.
4. Enter Event ID 4720.
5. Review account creation records.
6. Record the newly created account names.

**Event ID:** 4720

**Purpose:** Identify recently created accounts and investigate who created them.

#### Step 4: Investigate Successful Logins

1. Return to the Security log.
2. Select Filter Current Log.
3. Enter Event ID 4624.
4. Review successful login events.
5. Investigate activity between 30 November 2026 at 18:00 and 1 December 2026 at 08:00.
6. Record the accounts associated with the activity.

**Event ID:** 4624

**Purpose:** Identify accounts active during the suspicious period.

**Date format:** The lab uses DD/MM/YYYY.

#### Step 5: Correlate Investigation Evidence

1. Open the Notice Board.
2. Review employee information.
3. Open Mail.
4. Examine messages for legitimate explanations.
5. Compare account creation and login findings with the available information.

**Purpose:** Distinguish legitimate account activity from suspicious activity.

#### Step 6: Disable the Unauthorized Account

1. Return to Local Users and Groups.
2. Open the suspicious account.
3. Navigate to the General tab.
4. Select Account is disabled.
5. Click Apply.
6. Verify the result.

**Result:** Successfully disabling the unauthorized account reveals the completion flag.

## 4. Investigation Findings and Answers

| Finding | Result |
|---|---|
| Employee of the Month | Vihari |
| New intern | Buzz |
| Completion flag | `THM{b3tt1_d4ngs_l0ck3d_0ut}` |

## 5. Technical Concepts Learned

- Operating system fundamentals.
- Windows account management.
- Standard versus administrative privileges.
- Local security groups.
- User account enumeration.
- Windows Security event logging.
- Account creation monitoring.
- Successful authentication monitoring.
- Suspicious account investigation.
- Basic incident containment.

## 6. SOC Analyst Relevance

This challenge demonstrates foundational activities performed by SOC analysts.

**Account Monitoring:** Identifying unfamiliar or newly created accounts.

**Privilege Monitoring:** Reviewing administrator group membership.

**Authentication Monitoring:** Investigating successful login activity.

**Log Analysis:** Filtering Windows Security events by Event ID.

**Incident Investigation:** Correlating account activity with other evidence.

**Containment:** Disabling an unauthorized account.

These activities are relevant to Windows endpoint monitoring and identity-related security investigations.

## 7. Completion Summary

| Item | Status |
|---|---|
| Room completion | 100% |
| Tasks completed | 6 |
| Account investigation | Completed |
| Event ID analysis | Completed |
| Unauthorized account disabled | Completed |

## 8. References

- TryHackMe: https://tryhackme.com/
- Microsoft Windows Security Auditing documentation:
  https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/

---

**Author:** Hamza Malik  
**GitHub:** https://github.com/hamzamalik97  
**Learning Path:** SOC Analyst / Blue Team  
**Event:** TryHackMe Advent of Cyber 2026

*Personal educational notes based on hands-on lab completion. Task descriptions are summarized rather than reproduced verbatim.*
