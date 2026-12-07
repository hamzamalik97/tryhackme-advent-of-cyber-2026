# Day 06 - hLLM Alone

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Difficulty:** Easy  
**Focus:** Large Language Models (LLMs), AI Security, Phishing Analysis

## Overview

Day 6 explores how Large Language Models (LLMs) generate text and how AI can assist security analysts with phishing detection and security research.

## Learning Objectives

- Understand how LLMs generate text.
- Learn next-token prediction.
- Understand transformer architecture.
- Identify AI hallucinations.
- Use LLMs for phishing email analysis.
- Apply multi-stage prompting for security research.

## Task 1 - Introduction

McSkidy investigates how attackers used AI to generate hundreds of personalised phishing emails.

Two AI agents are introduced:

- **ELF:** Everyday Language Friend.
- **AIDE:** AI Investigation and Detection Engine.

## Task 2 - The Machine Behind the Message

### 1. How LLMs Generate Text

LLMs work similarly to mobile autocomplete. They predict the most likely next word based on previously generated text.

They are trained on large amounts of text and learn language patterns, including professional emails and communication.

### 2. Next-Token Prediction

Next-token prediction is the process through which an LLM generates text.

1. Reads the existing message.
2. Predicts the most probable next token.
3. Adds the token.
4. Repeats until the output is complete.

A token is approximately one word, although words can be split into multiple tokens.

### 3. Transformer Architecture

Transformers are the architecture behind modern LLMs.

Unlike older systems that process text sequentially, transformers use attention mechanisms to understand relationships between tokens across the input.

This helps maintain context and consistency.

### 4. Using ELF

ELF (Everyday Language Friend) uses transformer-based LLM technology.

Example prompt:

`Write a short out-of-office message for the Christmas period.`

ELF generates natural language using patterns learned during training.

### 5. Hallucination

Hallucination occurs when an LLM generates information that sounds correct but is actually false.

Examples:
- Non-existent phone numbers.
- Fake company policies.
- Incorrect statistics.

**Important:** Fluent and confident responses are not necessarily accurate.

## Task 3 - Helping McSkidy With LLMs

### 1. Meet AIDE

AIDE (AI Investigation and Detection Engine) is an AI assistant designed to help SOC analysts with:

- Threat analysis.
- Incident investigation.
- Vulnerability identification.
- Security research.

### 2. LLM for Email Analysis

AIDE can analyse suspicious emails and identify phishing indicators.

**Practice prompt:**

```text
I will send you an email. Analyse whether it is phishing and explain why.
```

**Phishing Email Indicators:**

1. Suspicious sender domain: `warevile.thm`.
2. Suspicious URL: `tbfc-holiday-2026.thm`.
3. Urgency: Requests confirmation before Friday.
4. Reward bait: Promises a fully paid December holiday.

**Typosquatting:** Attackers register a domain that closely resembles a legitimate domain to make it appear trustworthy.

### 3. LLM for Security Research

LLMs can help analysts research unfamiliar systems and identify security risks.

McSkidy uses multi-stage prompting to secure Wareville Harbour.

**Step 1: Understand the environment**

`What is Wareville Harbour?`

**Step 2: Identify critical services**

`What services are most critical to protect there?`

**Step 3: Identify potential attacks**

`How can attackers exploit each of these services?`

**Multi-stage prompting:** Breaking a complex problem into smaller questions to understand the environment and obtain more useful answers.

This approach also helps identify potential AI hallucinations.

### 4. How Does AIDE Work?

LLMs can obtain information through:

1. **Training Data:** Previously learned information from large datasets.
2. **External Search:** Searching for updated information.
3. **Connectors:** Accessing organisational information through services such as Google Drive, Gmail, and Microsoft Teams.

### 5. Security Takeaway

AI can accelerate phishing investigations and security research. However, analysts must independently verify AI-generated findings instead of blindly trusting them.

## Challenge Questions and Answers

| # | Question | Answer |
|---|---|---|
| 1 | What does an LLM predict at each step? | `next token` |
| 2 | What is incorrect but convincing AI-generated information called? | `hallucination` |
| 3 | What phrase does ELF use to describe next-token prediction? | `one token at a time` |
| 4 | What suspicious URL did AIDE highlight? | `https://tbfc-holiday-2026.thm/confirm` |
| 5 | What attack makes the sender look trusted? | `Typosquatting` |
| 6 | What flag was obtained after securing the lighthouse sensor? | `THM{lighthouse_secured!}` |

## Key Concepts Learned

- Large Language Models (LLMs)
- Next-Token Prediction
- Transformer Architecture
- AI Hallucinations
- Phishing Analysis
- Typosquatting
- Multi-Stage Prompting
- AI-Assisted Security Research

## Completion

**Room:** hLLM Alone  
**Status:** Completed (100%)  
**Platform:** TryHackMe Advent of Cyber 2026  
**Day:** 06
