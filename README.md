<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
</head>
<body>

<h1>Cloud Honeypot Threat Detection System</h1>

<h2>Project Title</h2>
<p>Cloud Honeypot Threat Detection System using AWS</p>

<h2>Project Objective</h2>
<p>
The objective of this project is to design and deploy a cloud-based honeypot environment
that intentionally exposes vulnerable services to attract real-world attackers,
capture malicious activity, and analyze threats using AWS-native logging, monitoring,
and alerting services.
</p>

<hr>

<h2>PHASE 1 — Environment & Infrastructure Setup</h2>

<h3>Objective</h3>
<p>
Establish a secure and isolated AWS environment to host a honeypot EC2 instance.
</p>

<h3>Tasks Completed</h3>
<ul>
    <li>Created an AWS account using Free Tier</li>
    <li>Enabled Multi-Factor Authentication (MFA) for IAM user</li>
    <li>Created a custom VPC with CIDR 10.10.0.0/16</li>
    <li>Created a public subnet with CIDR 10.10.1.0/24</li>
    <li>Attached an Internet Gateway to the VPC</li>
    <li>Configured route table with 0.0.0.0/0 route</li>
    <li>Associated the public subnet with the route table</li>
    <li>Created a security group allowing SSH (22) and HTTP (80)</li>
    <li>Created an EC2 key pair</li>
    <li>Launched an Ubuntu EC2 instance</li>
</ul>

<img src="screenshots/phase-1-infrastructure/ec2-launched.png" alt="Phase 1 Infrastructure Screenshots">
<img src="screenshots/phase-1-infrastructure/security-groups.png" alt="Phase 1 Infrastructure Screenshots">
<img src="screenshots/phase-1-infrastructure/subnet-created.png" alt="Phase 1 Infrastructure Screenshots">
<img src="screenshots/phase-1-infrastructure/vpc-created.png" alt="Phase 1 Infrastructure Screenshots">

<h3>Outcome</h3>
<p>
A fully functional, internet-accessible AWS infrastructure was deployed for honeypot operations.
</p>

<p>Status: Completed</p>

<hr>

<h2>PHASE 2 — Honeypot Deployment & Configuration</h2>

<h3>Objective</h3>
<p>
Configure the EC2 instance to act as a realistic honeypot and attract attackers.
</p>

<h3>Tasks Completed</h3>
<ul>
    <li>Connected to EC2 instance using SSH</li>
    <li>Updated system packages</li>
    <li>Installed and enabled Apache HTTP Server</li>
    <li>Deployed a fake administrator login page</li>
    <li>Verified public access to HTTP service</li>
    <li>Verified SSH authentication logging</li>
</ul>

<img src="screenshots/phase-2-honeypot/apache-running.png" alt="Phase 2 Honeypot Screenshots">
<img src="screenshots/phase-2-honeypot/fake-login.png" alt="Phase 2 Honeypot Screenshots">
<img src="screenshots/phase-2-honeypot/ssh-connected.png" alt="Phase 2 Honeypot Screenshots">
<h3>Outcome</h3>
<p>
The EC2 instance now exposes SSH and HTTP services and behaves as a honeypot.
</p>

<p>Status: Completed</p>

<hr>

<h2>PHASE 3 — Logging & Network Traffic Monitoring</h2>

<h3>CloudTrail Configuration</h3>
<ul>
    <li>Enabled AWS CloudTrail across all regions</li>
    <li>Configured logging for read and write management events</li>
    <li>Stored CloudTrail logs in an S3 bucket</li>
</ul>

<h3>VPC Flow Logs Configuration</h3>
<ul>
    <li>Enabled VPC Flow Logs for the honeypot VPC</li>
    <li>Captured accepted and rejected traffic</li>
    <li>Sent logs to CloudWatch Logs</li>
    <li>Verified Flow Logs status as active</li>
</ul>

<img src="screenshots/phase-3-logging/cloudtrail-enabled.png" alt="Phase 3 Logging Screenshots">
<img src="screenshots/phase-3-logging/cloudwatch-log-group.png" alt="Phase 3 Logging Screenshots">
<img src="screenshots/phase-3-logging/vpc-flow logs.png" alt="Phase 3 Logging Screenshots">
<img src="screenshots/phase-3-logging/vpc-flow-logs.png" alt="Phase 3 Logging Screenshots">

<h3>Outcome</h3>
<p>
AWS API activity and network traffic are continuously logged for monitoring and analysis.
</p>

<p>Status: Completed</p>

<hr>

<h2>PHASE 4 — Attack Detection & Analysis</h2>

<h3>Objective</h3>
<p>
Detect and analyze real-world attacker activity using system logs and AWS logging services.
</p>

<h3>Observed Attack Activities</h3>
<ul>
    <li>SSH reconnaissance</li>
    <li>Username enumeration</li>
    <li>Pre-authentication scanning</li>
</ul>

<h3>Sample Evidence</h3>
<pre>
Invalid user from 64.62.197.17
Connection closed by invalid user [preauth]
</pre>

<h3>Attack Summary</h3>
<table border="1">
    <tr>
        <th>IP Address</th>
        <th>Attack Type</th>
        <th>Target Port</th>
        <th>Risk Level</th>
    </tr>
    <tr>
        <td>64.62.197.17</td>
        <td>SSH Reconnaissance</td>
        <td>22</td>
        <td>Medium</td>
    </tr>
</table>

<img src="screenshots/phase-4-detection/auth-log-attacks.png" alt="Phase 4 Detection Screenshots">
<img src="screenshots/phase-4-detection/flow-log-traffic.png" alt="Phase 4 Detection Screenshots">
<img src="screenshots/phase-4-detection/ssh-recon-evidence.png" alt="Phase 4 Detection Screenshots">

<h3>Outcome</h3>
<p>
Real attacker activity was detected and analyzed without using managed threat detection services.
</p>

<p>Status: Completed</p>

<hr>

<h2>PHASE 5 — Alerting & Incident Notifications</h2>

<h3>Objective</h3>
<p>
Implement automated alerting to notify administrators when suspicious activity occurs.
</p>

<h3>Tasks Completed</h3>
<ul>
    <li>Created an SNS topic for security alerts</li>
    <li>Subscribed email notifications to SNS</li>
    <li>Configured CloudWatch alarm for high SSH activity</li>
    <li>Configured CloudWatch alarm for high inbound network traffic</li>
</ul>

<img src="screenshots/phase-5-alerting/cloudwatch-alarm.png" alt="Phase 5 Alerting Screenshots">
<img src="screenshots/phase-5-alerting/cloudwatch-alarm1.png" alt="Phase 5 Alerting Screenshots">
<img src="screenshots/phase-5-alerting/cloudwatch-alarm2.png" alt="Phase 5 Alerting Screenshots">
<img src="screenshots/phase-5-alerting/cloudwatch-alarm3.png" alt="Phase 5 Alerting Screenshots">
<img src="screenshots/phase-5-alerting/email-alerts.png" alt="Phase 5 Alerting Screenshots">
<img src="screenshots/phase-5-alerting/sns-topic.png" alt="Phase 5 Alerting Screenshots">

<h3>Outcome</h3>
<p>
Suspicious activity triggers automated alerts and email notifications in real time.
</p>

<p>Status: Completed</p>

<hr>

<h2>PHASE 6 — Attack Capture & Analysis</h2>

<h3>Objective</h3>
<p>
Capture real attacker data and perform detailed threat analysis.
</p>

<h3>Analysis Performed</h3>
<ul>
    <li>Analyzed SSH authentication logs</li>
    <li>Extracted attacker IPs using regex-based parsing</li>
    <li>Identified automated attack patterns</li>
    <li>Performed WHOIS enrichment for attacker IPs</li>
    <li>Reviewed Apache logs for web-based attacks</li>
</ul>

<img src="screenshots/phase-6-analysis/baseline-monitoring-no-attacks.png" alt="Phase 6 Analysis Screenshots">


<h3>Outcome</h3>
<p>
Multiple external IPs were identified performing SSH reconnaissance and scanning.
No malicious HTTP or malware delivery attempts were observed.
</p>

<p>Status: Completed</p>

<hr>

<h2>Final Conclusion</h2>
<p>
This project demonstrates a complete cloud security workflow, from infrastructure setup
to attack detection, alerting, and forensic analysis. The honeypot successfully captured
real-world attacker behavior and provided hands-on SOC-style experience using AWS-native
tools and Linux log analysis.
</p>

</body>
</html>
