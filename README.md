
# AWS CloudWatch + SNS Monitoring Project

## Project Overview

This project demonstrates how to monitor an AWS EC2 instance using Amazon CloudWatch and send email notifications through Amazon SNS when CPU utilization crosses a defined threshold.

## AWS Services Used

- Amazon EC2
- Amazon CloudWatch
- Amazon SNS
- Security Groups
- VPC
- Nginx

## Project Architecture

EC2 Instance
      │
      ▼
CloudWatch Alarm
      │
      ▼
SNS Topic
      │
      ▼
Email Notification

## Implementation Steps

1. Created an EC2 instance in AWS.
2. Installed and configured Nginx web server.
3. Created an SNS topic.
4. Added an email subscription and confirmed it.
5. Created a CloudWatch Alarm based on CPU Utilization.
6. Linked the CloudWatch Alarm with the SNS topic.
7. Generated CPU load using the `stress` command to test the alarm.
8. Verified that the email notification was received successfully.

## Commands Used

### Install Nginx

```bash
sudo dnf install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
```

### Install Stress Tool

```bash
sudo dnf install stress -y
```

### Generate CPU Load

```bash
stress --cpu 2 --timeout 300
```

## Project Outcome

Successfully configured AWS CloudWatch monitoring with Amazon SNS notifications. The CloudWatch alarm detected high CPU utilization and automatically sent an email alert through SNS.

## Screenshots

- Running EC2 Instance
- CloudWatch Alarm
- SNS Email Notification

## Skills Demonstrated

- AWS EC2
- Linux
- Nginx
- Amazon CloudWatch
- Amazon SNS
- Monitoring
- Alerting
- Basic Troubleshooting
