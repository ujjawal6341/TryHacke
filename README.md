# TryHackMe: Pyrat - Walkthrough & Security Analysis

## Overview
This repository contains personal notes, methodology, and security analysis for the **Pyrat** room on [TryHackMe](https://tryhackme.com/).

The lab focuses on custom Python socket interaction, handling dynamic input vulnerabilities, source code enumeration, and privilege escalation concepts.

---

## Technical Summary

| Category | Details |
| :--- | :--- |
| **OS** | Linux |
| **Difficulty** | Easy / Medium |
| **Focus Areas** | Socket Enumeration, Input Sanitization, Git Forensics, Privilege Escalation |

---

## Methodology & Key Concepts

### 1. Reconnaissance & Port Scanning
* Performed initial service discovery to map open ports and identify non-standard listening services.
* **Key Concept:** Custom network applications often run on non-standard ports instead of default HTTP/HTTPS ports (80/443).

### 2. Custom Application Analysis
* Connected to the target service to analyze how raw network inputs are parsed.
* **Security Insight:** Identified improper handling of user input where untrusted strings are evaluated directly by the execution engine (e.g., dynamic code execution via unsafe functions like `eval()` or `exec()`).

### 3. Internal Enumeration & Source Code Inspection
* Analyzed application source code and hidden environment files to understand program logic and control flow.
* Inspected version control repository history (`.git`) for residual development artifacts and sensitive configuration details.

### 4. Privilege Escalation
* Evaluated local host permissions and file ownership to understand system access boundaries and administrative controls.

---

## Defensive Remediations

To mitigate the vulnerabilities demonstrated in this lab, the following secure coding practices should be applied:

### 1. Avoid Unsafe Input Evaluation
Do not pass untrusted user input directly into dynamic code evaluation functions.

* **Insecure Practice:**
  ```python
  # Vulnerable: Accepts arbitrary input and executes it directly
  user_input = connection.recv(1024).decode()
  result = eval(user_input)
  ```

```python
import ast

user_input = connection.recv(1024).decode().strip()

# Safe: Only parses safe literals (strings, numbers, tuples, lists, dicts)
try:
    safe_data = ast.literal_eval(user_input)
except (ValueError, SyntaxError):
    print("Invalid input")
    
```
