# Introduction
We are using [Datadog][link1] which is a third party hosted application.
The reason we are using it is because there was we were able to get the pro
level of service for free until the end of the year and figured it was worth a
shot using it. It integrates with GCP and around 200 applications and services.

>It's possible that other solutions could be played with which are more hands on
like Zabbix, Prometheus, or others. But as a robust and easy to use base Datadog
fits the bill.  

![Datadog Dashboard][dd_dashboard]  
*Dashboard view*

## GCP Integration
For GCP Datadog has an integration which you can bring up just by providing the
service account key JSON file.

1. The first step is to get the key for the service account for the account/project
you want to monitor with Datadog. Is to go to the __IAM & Admin > Service accounts >
Hamburger > Create key__
2. Download the key as a JSON file.
3. On Datadog go to __Integrations > Google Compute Engine__
4. From there upload/add the key you just downloaded.
5. Give it some time.
6. View prebuilt dashboard by going to __Dashboards > Dashboard List > Google Compute Engine__

## Agent
An agent can be

## Alerts
Alerts can be set up to send an alert when a certain condition has/hasn't been met.
We have it integrated into Slack.




[dd_dashboard]: images/DD_Dashboard.PNG

[link1]:datadoghq.com
