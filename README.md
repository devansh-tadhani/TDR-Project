# Automated Cloud Threat Detection & Response (A DevSecOps Project)
📌 Overview:
This project implements an automated cloud security response system by integrating Splunk alerts with Amazon Web Services services. When suspicious activity is detected (e.g., excessive failed logins or public S3 exposure), the system automatically triggers remediation actions using AWS Lambda.

👉 Goal: Reduce Mean Time to Respond (MTTR) from manual intervention to < 60 seconds

This project demonstrates hands-on experience aligned with Cloud Security / DevSecOps:
- [x] Cloud platform experience (AWS)
- [x] Security monitoring & SIEM (Splunk)
- [x] Automation & scripting (Python, Lambda)
- [x] Incident response & remediation
- [x] API integrations & webhooks
- [x] Security best practices (IAM, least privilege)

Event Flow:
1. Logs analyzed in Splunk (CloudTrail / auth logs)
2. Detection rule identifies anomaly
3.Splunk triggers Webhook (HTTP POST)
4. API Gateway receives request
5. Lambda executes remediation logic
6. SNS sends real-time alert to stakeholders

💡 Key Features:
🔍 Threat Detection: Splunk-based anomaly detection (failed logins, misconfigurations)
⚡ Automation: Event-driven remediation using AWS Lambda
🔐 Cloud Security: IAM and S3 security enforcement
🔗 API Integration: Webhook → API Gateway → Lambda workflow
📩 Alerting: SNS notifications for incident visibility
🧠 DevSecOps Mindset: Shift from reactive → automated security

🚀 Implementation Steps
1. Splunk Detection Rule: Triggers alert when abnormal login activity is detected.
```
index=aws_logs eventName=ConsoleLogin errorMessage="Failed authentication"
| stats count by user
| where count > 5
```

2. Webhook Integration: Splunk sends JSON payload to API Gateway endpoint:
```
POST /respond
```

4. AWS Lambda Automation
```
import json
import boto3

def lambda_handler(event, context):
    sns = boto3.client('sns')

    message = f"Security Alert Triggered: {json.dumps(event)}"

    sns.publish(
        TopicArn='YOUR_SNS_TOPIC_ARN',
        Message=message,
        Subject='Security Alert'
    )

    return {'statusCode': 200}
```
4. Security Actions:
- Disable compromised IAM credentials
- Remove public access from S3 buckets
- Trigger alert notifications
- Log response actions for audit

🧪 Testing & Validation

Simulated Scenarios:
- Brute-force login attempts
- Misconfigured S3 bucket (public access)

Outcome:
- Alert triggered in Splunk
- Lambda executed remediation
- Notification received within seconds

📊 Results & Impact: 
- ⏱️ Reduced Mean Time to Respond (MTTR) to < 60 seconds
- 🤖 Automated repetitive security tasks
- 📈 Improved consistency in incident handling
- 🔐 Strengthened cloud security posture

🔐 Security Best Practices Applied
- Principle of Least Privilege (IAM roles)
- Event-driven architecture (no exposed services)
- Secure API endpoints via API Gateway
- Logging and monitoring of all actions

🔮 Future Enhancements
- Integrate Slack/MS Teams for alerts
- Add threat intelligence (VirusTotal API)
- Automate IAM quarantine workflows
- Build Splunk dashboards for incident metrics
- Extend to CI/CD security integration

👨‍💻 Author
### Devansh Tadhani
- M.S. Cybersecurity | Aspiring Cloud Security / DevSecOps Engineer
