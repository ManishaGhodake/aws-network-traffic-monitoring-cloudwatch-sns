# AWS EC2 Network Traffic Monitoring and Email Alerting using CloudWatch and SNS.

AWS EC2 Network Traffic Monitoring and Alerting System Using CloudWatch and SNS

You can publish this project on GitHub as a beginner-friendly AWS Cloud project. Below is a complete project document, including architecture, implementation, configuration, testing, GitHub folder structure, and a ready-to-use README.

The project uses only two AWS services:

Amazon CloudWatch – Monitors EC2 inbound network traffic and detects threshold breaches.

Amazon SNS – Sends email notifications when CloudWatch alarms change state.

EC2 is the monitored resource, not an additional monitoring service.

1. Project overview
Project title: AWS EC2 Network Traffic Monitoring and Alerting System Using Amazon CloudWatch and SNS

Project objective:

The main objective of this project is to monitor incoming network traffic on an Amazon EC2 instance using Amazon CloudWatch. When incoming network traffic exceeds a predefined threshold, CloudWatch triggers an alarm and Amazon SNS automatically sends an email notification to the subscribed user.

This solution helps administrators identify unusual network traffic activity and monitor EC2 network performance.

2. Architecture diagram
Amazon EC2 Instance

Generates and receives network traffic

Amazon CloudWatch

Monitors NetworkIn metric and evaluates threshold

Amazon SNS

Receives alarm notification and sends email

User Email Inbox

Receives ALARM and OK notifications

3. AWS services used
AWS service

Description

Usage

Amazon EC2

Virtual server

Resource being monitored

Amazon CloudWatch

Monitoring service

Collects NetworkIn metrics and creates alarms

Amazon SNS

Notification service

Sends automated email alerts

Monitoring metric: NetworkIn

Namespace: AWS/EC2

Metric name: NetworkIn

Statistic: Average

Period: 300 seconds

Unit: Bytes

Threshold: Greater than 5 (initial testing configuration)

Note: Your email reported a metric value of 691.0 against a threshold of 5.0. These are the actual values from your successful test, not recommended production thresholds.

4. Project implementation step by step
Step 1: Launch EC2 instance
Open AWS Management Console.

Navigate to Amazon EC2.

Click Launch Instance.

Select Amazon Linux.

Choose instance type t2.micro.

Configure key pair and security group.

Launch the instance.

Step 2: Create SNS topic
Open Amazon SNS.

Select Topics.

Click Create topic.

Select Standard.

Enter topic name:


text
EC2-Monitoring
6. Click Create topic.

Step 3: Create SNS email subscription
Open the EC2-Monitoring topic.

Click Create subscription.

Select protocol: Email.

Enter your email address.

Click Create subscription.

Open your email inbox.

Confirm the subscription.

Step 4: Configure CloudWatch metric
Open Amazon CloudWatch.

Select Metrics.

Select EC2.

Select Per-Instance Metrics.

Find your EC2 instance.

Select NetworkIn.

CloudWatch now displays the incoming network traffic metric.
Step 5: Create CloudWatch alarm
Navigate to CloudWatch → Alarms.

Click Create alarm.

Select NetworkIn metric.

Configure the following:

Parameter

Configuration

Alarm name

al1

Metric

NetworkIn

Statistic

Average

Period

5 minutes

Threshold type

Static

Condition

GreaterThanThreshold

Threshold

5

Evaluation periods

1

Datapoints to alarm

1

5. Click Next.

Step 6: Integrate CloudWatch with SNS
Configure the notification actions:

Alarm state

SNS topic

ALARM

EC2-Monitoring

OK

EC2-Monitoring

INSUFFICIENT_DATA

Optional

Select your SNS topic for the ALARM and OK states.

Click Next and create the alarm.
5. Project testing and validation
This is an important section to include in your GitHub documentation because it proves that you implemented and tested the project.



