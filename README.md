🌐 Website Health Monitoring & Risk Classification System

📌 Overview

The Website Health Monitoring & Risk Classification System is a Bash scripting project that automates the process of analyzing a website's health and availability. It performs multiple network and web service checks to determine whether a target website is reachable, responsive, and potentially exposing sensitive information.

This project simulates a simplified SOC (Security Operations Center) workflow by validating a target, checking network connectivity, analyzing HTTP responses, and classifying the website's risk level.

🎯 Objectives
Validate user input.
Verify DNS resolution.
Check network reachability.
Detect web service availability.
Analyze HTTP response codes.
Measure response time.
Check HTTP and HTTPS ports.
Inspect webpage content for predefined sensitive keywords.
Classify website exposure based on detected content.
Generate structured reports and logs.

⚙️ Technologies Used
Bash Shell Scripting
Linux Operating System
ping
host
curl
grep
wc
timeout
/dev/tcp

🛠️ Project Workflow
User Input
     │
     ▼
Input Validation
     │
     ▼
DNS Resolution
     │
     ▼
Reachability Test (Ping)
     │
     ▼
Port 80 & 443 Verification
     │
     ▼
HTTP Response Check
     │
     ▼
Response Time Measurement
     │
     ▼
Content Inspection
     │
     ▼
Risk Classification
     │
     ▼
Generate Report & Logs

📂 Project Structure
WebsiteHealthMonitor/
│
├── website_monitor.sh
├── reports/
│   └── report.txt
├── logs/
│   └── website.log
└── README.md

▶️ How to Run
1. Give execution permission
chmod +x website_monitor.sh
2. Execute the script
./website_monitor.sh google.com

or

bash website_monitor.sh google.com
🔎 How It Works
Step 1 – Input Validation

The script accepts one positional argument.

Example:

./website_monitor.sh google.com

If no target is provided, the script exits with an error message.

Step 2 – DNS Resolution

The host command verifies whether the domain can be resolved.

Example:

host google.com

If DNS resolution fails, the target is classified as Invalid Target.

Step 3 – Reachability Check

The ping command verifies whether the target is reachable.

If the target does not respond, it is classified as an Inactive Target, and the script stops.

Step 4 – Port Verification

The script checks:

Port 80 (HTTP)
Port 443 (HTTPS)

using Bash's /dev/tcp feature.

Step 5 – HTTP Response Analysis

The script retrieves the HTTP response code using curl.

Examples:

Status Code	Meaning
200	Website is healthy
301	Permanent Redirect
302	Temporary Redirect
403	Access Forbidden
404	Page Not Found
500	Internal Server Error
Step 6 – Response Time

The script measures the time taken for the web server to respond.

Lower response times generally indicate better performance.

Step 7 – Content Inspection

The webpage content is scanned for predefined keywords such as:

password
admin
login
secret
confidential
token
apikey

The number of matches is counted to estimate potential exposure.

Step 8 – Risk Classification

The project classifies websites into three categories:

Keyword Matches	Classification
0	Public Content
1–9	Moderate Exposure
10 or more	High Exposure
📄 Sample Output
==========================================
Website Health Monitoring Report
==========================================

Target              : google.com
DNS                 : Resolved
Reachable           : YES
Port 80             : OPEN
Port 443            : OPEN
HTTP Status         : 200
HTTP Classification : Healthy Web Service
Response Time       : 0.132s
Keyword Matches     : 1
Risk Level          : Moderate Exposure

Monitoring Completed.
📖 Understanding the Output
Field	Description
Target	Website provided by the user
DNS	Indicates whether the domain resolves successfully
Reachable	Shows if the host responds to network requests
Port 80	Indicates whether HTTP service is available
Port 443	Indicates whether HTTPS service is available
HTTP Status	Server response code
HTTP Classification	Classification based on the response code
Response Time	Time taken by the server to respond
Keyword Matches	Number of predefined keywords detected
Risk Level	Estimated exposure classification

📁 Generated Files
Report
reports/report.txt

Contains the detailed monitoring report.

Log
logs/website.log

Stores historical monitoring information with timestamps.

🎯 Learning Outcomes

Through this project, I gained practical experience with:

Bash Scripting
Linux Command-Line Utilities
Network Monitoring
HTTP Status Analysis
DNS Resolution
Port Scanning using Bash
Log Management
Automation
Basic SOC-style Analysis
Report Generation

🚀 Future Enhancements

Email notifications
Slack/Discord alerts
SSL certificate expiry checks
Cron job automation
CSV/JSON report export
Multi-website monitoring
Dashboard visualization
Email/SMS alerts
LinkedIn Post

🚀 Excited to share my latest project: Website Health Monitoring & Risk Classification System using Bash!

I recently developed a Linux-based automation project that monitors the health of a website and performs a basic security-oriented assessment using Bash scripting and standard Linux utilities.
