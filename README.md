# TryHackMe: Pyrat - Walkthrough & Security Analysis

## Overview

This repository documents my methodology, observations, and defensive security analysis while completing the **Pyrat** room on **TryHackMe**.

The objective of this lab is to practice structured penetration testing techniques, including service enumeration, interaction with a custom Python socket application, secure code analysis, source code enumeration, Git repository forensics, and privilege escalation assessment.

> **Note:** This repository focuses on the security concepts, methodology, and remediation strategies rather than providing a step-by-step exploitation guide.

---

# Lab Information

| Category             | Details                                                                               |
| -------------------- | ------------------------------------------------------------------------------------- |
| **Platform**         | TryHackMe                                                                             |
| **Room**             | Pyrat                                                                                 |
| **Operating System** | Linux                                                                                 |
| **Difficulty**       | Easy / Medium                                                                         |
| **Primary Focus**    | Service Enumeration, Python Application Security, Git Forensics, Privilege Escalation |

---

# Skills Demonstrated

* Network reconnaissance
* Service enumeration
* Analysis of custom socket-based applications
* Python application security assessment
* Secure code review
* Git repository forensics
* Linux privilege enumeration
* Vulnerability identification
* Defensive security recommendations

---

# Technical Methodology

## 1. Reconnaissance & Service Enumeration

The assessment began with network reconnaissance to identify active hosts, open ports, and exposed services.

### Objectives

* Discover running services
* Identify non-standard network ports
* Fingerprint exposed applications
* Determine the attack surface

### Security Insight

Custom applications frequently listen on high-numbered or non-standard ports rather than conventional HTTP/HTTPS ports (80/443). Comprehensive enumeration should therefore include the full TCP port range whenever possible.

---

## 2. Custom Application Analysis

A direct connection was established with the custom socket service to observe how client input was processed and interpreted.

### Objectives

* Understand application behavior
* Identify input handling mechanisms
* Analyze command execution logic
* Detect insecure coding practices

### Security Insight

The application accepted untrusted user input and evaluated it directly through Python's dynamic execution mechanisms.

This represents a classic **Code Injection** vulnerability because attacker-controlled input can be interpreted as executable code.

Examples of dangerous functions include:

* `eval()`
* `exec()`
* `compile()`

Applications should never execute user-controlled data without strict validation or sandboxing.

---

## 3. Source Code Enumeration

After gaining access to the application environment, source code and configuration files were examined to understand the application's internal logic.

### Areas Reviewed

* Python source files
* Hidden configuration files
* Environment variables
* Credentials
* Application structure

### Security Insight

Developers often leave sensitive information inside configuration files, backup files, or environment variables that may expose:

* Credentials
* API keys
* Database information
* Internal paths
* Debug configurations

These artifacts significantly increase the attack surface if left accessible.

---

## 4. Git Repository Forensics

Version control metadata was inspected to identify historical information that remained available within the repository.

### Areas Investigated

* Commit history
* Deleted files
* Previous configurations
* Historical credentials
* Development artifacts

### Security Insight

Even after sensitive files are deleted, Git preserves previous versions within its commit history unless the repository is properly sanitized.

Attackers frequently inspect exposed `.git` directories to recover:

* Secrets
* Passwords
* API tokens
* Source code
* Internal documentation

---

## 5. Privilege Escalation Assessment

Local enumeration was performed to identify opportunities for privilege escalation by reviewing system permissions and administrative controls.

### Areas Evaluated

* File permissions
* User groups
* Ownership
* Scheduled tasks
* Executable binaries
* Misconfigurations

### Security Insight

Privilege escalation often results from weak permission management rather than software vulnerabilities. Regular auditing of file ownership, permissions, and privileged binaries is essential to maintain system security.

---

# Defensive Recommendations

## Avoid Dynamic Code Execution

Executing untrusted user input with `eval()` or `exec()` introduces severe code execution risks.

### Insecure Example

```python
# Vulnerable: Executes attacker-controlled input
user_input = connection.recv(1024).decode()
result = eval(user_input)
```

### Secure Alternative

```python
import ast

user_input = connection.recv(1024).decode().strip()

try:
    # Safely parses Python literals only
    safe_data = ast.literal_eval(user_input)
except (ValueError, SyntaxError):
    print("Invalid input")
```

`ast.literal_eval()` safely parses Python literals such as strings, integers, lists, dictionaries, tuples, booleans, and `None`, while preventing arbitrary code execution.

---

# Security Lessons Learned

* Never trust user-controlled input.
* Avoid dynamic code execution whenever possible.
* Validate and sanitize all external input.
* Remove sensitive information from Git history before publishing repositories.
* Secure configuration files and environment variables.
* Apply the Principle of Least Privilege (PoLP) to minimize privilege escalation opportunities.
* Perform regular code reviews and security assessments throughout the software development lifecycle.

---

# Disclaimer

This repository is intended solely for educational purposes and authorized security training. All testing was conducted within the controlled TryHackMe lab environment. The techniques discussed here should only be applied to systems for which explicit authorization has been obtained.

# Python Code Analysis

The custom socket service accepts data from a client over a TCP connection. A common but dangerous implementation pattern is to directly evaluate user-supplied input using Python's `eval()` function.

## Vulnerable Implementation

```python
import socket

HOST = "0.0.0.0"
PORT = 8000

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind((HOST, PORT))
server.listen(1)

print(f"Listening on {HOST}:{PORT}")

client, address = server.accept()
print(f"Connection from {address}")

while True:
    user_input = client.recv(1024).decode().strip()

    if not user_input:
        break

    try:
        # ❌ Dangerous: Executes user-controlled input
        result = eval(user_input)
        client.send(str(result).encode())
    except Exception as e:
        client.send(str(e).encode())

client.close()
server.close()
```

### Why This Is Dangerous

The `eval()` function interprets the received input as Python code. If an attacker controls the input, arbitrary Python expressions may be executed by the application.

Potential impacts include:

* Arbitrary code execution
* Information disclosure
* File access
* System command execution
* Complete compromise of the application

---

## Secure Implementation

```python
import socket
import ast

HOST = "0.0.0.0"
PORT = 8000

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind((HOST, PORT))
server.listen(1)

print(f"Listening on {HOST}:{PORT}")

client, address = server.accept()
print(f"Connection from {address}")

while True:
    user_input = client.recv(1024).decode().strip()

    if not user_input:
        break

    try:
        # ✅ Safely parses only Python literals
        safe_value = ast.literal_eval(user_input)

        response = f"Received valid data: {safe_value}"
        client.send(response.encode())

    except (ValueError, SyntaxError):
        client.send(b"Invalid input")

client.close()
server.close()
```

### Why This Is Secure

`ast.literal_eval()` only evaluates safe Python literal types such as:

* Strings
* Numbers
* Lists
* Tuples
* Dictionaries
* Sets
* Booleans
* `None`

Unlike `eval()`, it cannot execute functions, import modules, or run arbitrary Python code, making it a significantly safer choice for processing untrusted input.

---

## Security Best Practices

* Never execute untrusted user input with `eval()` or `exec()`.
* Validate all incoming data before processing.
* Apply input allow-listing wherever possible.
* Use parameterized APIs instead of dynamic execution.
* Implement proper exception handling and logging.
* Run applications with the Principle of Least Privilege (PoLP).
* Perform regular secure code reviews and static analysis.
