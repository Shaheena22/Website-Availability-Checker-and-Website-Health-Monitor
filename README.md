# 🌐 Website Health Monitoring System

> A Linux Bash-based website monitoring and exposure classification tool that validates network reachability, detects active web services, analyzes HTTP responses, inspects webpage content, and classifies security exposure using rule-based decision logic.

![Bash](https://img.shields.io/badge/Bash-Scripting-green?style=for-the-badge&logo=gnubash)
![Linux](https://img.shields.io/badge/Linux-Ubuntu%20%7C%20Kali-blue?style=for-the-badge&logo=linux)
![HTTP](https://img.shields.io/badge/HTTP-Monitoring-orange?style=for-the-badge)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-SOC-red?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-success?style=for-the-badge)

---

# 📌 Overview

The **Website Health Monitoring System** is a lightweight Bash automation tool designed to perform basic website health monitoring and security exposure assessment.

The script accepts a domain name or IP address as input and follows a structured decision-making workflow to determine:

- Network reachability
- Active web service availability
- HTTP response classification
- Content inspection
- Website exposure level
- Structured monitoring report

This project demonstrates practical Linux scripting, networking concepts, HTTP analysis, shell automation, and cybersecurity fundamentals.

---

# 🎯 Features

✅ Target Validation

✅ Network Reachability Testing (ICMP)

✅ HTTP/HTTPS Detection

✅ HTTP Response Code Classification

✅ Webpage Content Inspection

✅ Keyword-Based Risk Detection

✅ Rule-Based Exposure Classification

✅ Structured Terminal Reports

✅ Lightweight Linux Automation

---

# 🛠 Technologies Used

| Technology | Purpose |
|------------|---------|
| Bash | Shell Automation |
| Linux | Execution Environment |
| curl | HTTP Request Handling |
| ping | Network Reachability |
| grep | Keyword Detection |
| wc | Match Counting |
| HTTP/HTTPS | Web Service Analysis |

---

# 📂 Project Structure

```
Website-Health-Monitoring-System/
│
├── monitor.sh
├── README.md
├── screenshots/
│   ├── input.png
│   ├── output.png
│   └── workflow.png
└── docs/
    └── Project_Report.pdf
```

---

# ⚙️ Workflow

```text
                User Input
                     │
                     ▼
            Input Validation
                     │
                     ▼
         Network Reachability Test
                     │
         ┌───────────┴───────────┐
         │                       │
     Unreachable            Reachable
         │                       │
         ▼                       ▼
  Inactive Target      HTTP Service Detection
                                 │
                  ┌──────────────┴──────────────┐
                  │                             │
            No HTTP Service               HTTP Active
                  │                             │
                  ▼                             ▼
            Non-Web Host           HTTP Response Analysis
                                              │
                                              ▼
                                   Content Inspection
                                              │
                                              ▼
                                   Exposure Classification
                                              │
                                              ▼
                                  Structured Monitoring Report
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Website-Health-Monitoring-System.git
```

Navigate into the project

```bash
cd Website-Health-Monitoring-System
```

Give execution permission

```bash
chmod +x monitor.sh
```

Run

```bash
./monitor.sh google.com
```

---

# 💻 Usage

Scan a website

```bash
./monitor.sh google.com
```

Scan an IP

```bash
./monitor.sh 192.168.1.20
```

---

# 🔍 Monitoring Process

## 1️⃣ Input Validation

Checks whether the target has been supplied.

Example

```
./monitor.sh
```

Output

```
No target specified.
```

---

## 2️⃣ Reachability Test

Uses

```bash
ping
```

to verify network connectivity.

Possible Results

- Reachable
- Unreachable

---

## 3️⃣ Web Service Detection

Uses

```bash
curl
```

to determine whether HTTP or HTTPS services are active.

Possible Results

- Active Website
- Non-Web Host

---

## 4️⃣ HTTP Response Classification

| Status Code | Classification |
|-------------|----------------|
| 200 | Website Active |
| 301 | Permanent Redirect |
| 302 | Temporary Redirect |
| Others | Unexpected Response |

---

## 5️⃣ Content Inspection

When HTTP Status = **200**

The webpage source is downloaded using

```bash
curl
```

Sensitive keywords are detected using

```bash
grep
```

Example keywords

- login
- admin
- password
- portal
- dashboard
- confidential

---

## 6️⃣ Exposure Classification

| Keyword Matches | Risk Level |
|----------------|------------|
| 0 | Public Website |
| 1–10 | Moderate Exposure |
| >10 | High Exposure Risk |

---

# 📊 Sample Output

```text
=======================================

Website Health Monitoring Report

=======================================

Target              : google.com

Reachability        : Reachable

Web Service         : Active

HTTP Response Code  : 200 OK

Keyword Matches     : 2

Risk Classification : Moderate Exposure

Status              : Monitoring Completed

=======================================
```

---

# 🧠 Decision Logic

```
Input Available?

      │

      ▼

Ping Successful?

      │

      ▼

HTTP Available?

      │

      ▼

HTTP 200?

      │

      ▼

Inspect Content

      │

      ▼

Count Keywords

      │

      ▼

Classify Risk

      │

      ▼

Generate Report
```

---

# 📋 Commands Used

| Command | Description |
|----------|-------------|
| ping | Network connectivity |
| curl | HTTP requests |
| grep | Keyword search |
| wc | Count matches |
| echo | Terminal output |
| if | Decision making |
| elif | Multiple conditions |
| exit | Program termination |

---

# 📈 Skills Demonstrated

- Linux Administration
- Bash Scripting
- Shell Automation
- HTTP Protocol Analysis
- Network Troubleshooting
- Cybersecurity Fundamentals
- Web Monitoring
- Conditional Programming
- Text Processing
- Risk Classification

---

# 🎓 Learning Outcomes

This project strengthened practical knowledge in:

- Bash Scripting
- Linux Networking
- ICMP Protocol
- HTTP/HTTPS Communication
- Conditional Decision Logic
- Shell Automation
- Website Monitoring
- Basic Security Assessment

---
