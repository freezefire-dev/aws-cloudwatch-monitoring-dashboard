# AWS Cloud Monitoring & Alerting using Amazon CloudWatch

## Project Overview
Built an AWS Cloud Monitoring and Alerting solution using Amazon EC2, CloudWatch Agent, CloudWatch Dashboards, and Amazon SNS.

The project monitors EC2 instance performance and provides visibility into important system metrics through a centralized dashboard.

## Architecture
- Amazon EC2 – Ubuntu Server 24.04
- Amazon CloudWatch – Metrics collection and monitoring
- CloudWatch Agent – Memory and disk metrics
- CloudWatch Dashboard – Centralized monitoring
- Amazon SNS – Email notifications

## Features
- Monitors CPU utilization.
- Collects memory utilization metrics.
- Tracks disk usage.
- Monitors network traffic (NetworkIn and NetworkOut).
- Displays metrics in a centralized CloudWatch dashboard.
- Configures an alarm when average CPU utilization exceeds 80%.
- Uses SNS email notifications for alerts.

## Technologies Used
AWS EC2, Amazon CloudWatch, CloudWatch Agent, Amazon SNS, IAM, Ubuntu Linux.

## Implementation Steps
1. Launched an Ubuntu EC2 instance.
2. Created and attached an IAM role with CloudWatch Agent permissions.
3. Installed and configured the CloudWatch Agent.
4. Enabled memory and disk metrics collection.
5. Verified metrics in the CloudWatch console.
6. Created a CloudWatch dashboard with CPU, memory, disk, and network graphs.
7. Configured a CPU utilization alarm with an 80% threshold.
8. Set up SNS email notifications.

## Learning Outcomes
- Hands-on experience with AWS monitoring services.
- Understanding of CloudWatch metrics and dashboards.
- Configuring IAM roles and permissions.
- Linux server administration.
- Setting up monitoring alerts and notifications.

## Future Improvements
- Add additional CloudWatch alarms.
- Monitor multiple EC2 instances.
- Explore automated incident notifications.

**Project Status:** Completed
