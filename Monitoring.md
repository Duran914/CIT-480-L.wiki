[Installation](#installation)
We are using [Datadog][link1] which is a third party hosted application. The reason we are using it is because there was we were able to get the pro level of service for free until the end of the year and figured it was worth a shot using it. It integrates with GCP and around 200 applications and services.

>It's possible that other solutions could be played with which are more hands on like Zabbix, Prometheus, or others. But as a robust and easy to use base Datadog fits the bill.  

![Datadog Dashboard][dd_dashboard]  
*Dashboard view*

## GCP Integration
For GCP Datadog has an integration which you can bring up just by providing the service account key JSON file.

1. The first step is to get the key for the service account for the account/project you want to monitor with Datadog. Is to go to the __IAM & Admin > Service accounts > Hamburger > Create key__
2. Download the key as a JSON file.
3. On Datadog go to __Integrations > Integrations > Google Cloud Platform__
![GCP Integration Screen][dd_integration1]
4. Click __Configuration__ tab. And then the Upload Private Key File button.
5. Give it some time. Eventually it will say you integration is working.
6. View prebuilt dashboard by going to __Dashboards > Dashboard List > Google Compute Engine__

## Agent
An agent can be installed onto each instance either through a simple bash command or can be part of an Ansible deployment.

### Installation
  * Command line installation
  >Also available through __Integrations > Agents > CentOS/Redhat__

    ```
    DD_API_KEY=1270ce598eb634ff80e4009f39821129 bash -c "$(curl -L https://raw.githubusercontent.com/DataDog/datadog-agent/master/cmd/agent/install_script.sh)"
    ```


## Alerts
Alerts are sent to the groups Slack in the #alerts channel.
### Monitors
Monitors are set up to trigger an alert. There are many different options or setting that can be monitored. They range from simple host check to more complex things like forecasts and anomalies.

>Agent must be installed on the instances to get the most robust monitoring options

To see a list of already configured monitors go to __Monitors > Manage Monitors__

To create a new monitor go to __Monitors > New Monitor__ and you will be presented with the following screen.

![Monitor Types][dd_monitors]

We will walk through setting up a simple host check. Select Host from the list.

[Monitor Documentation][link2]





[dd_dashboard]: images/DD_Dashboard.PNG
[dd_integration1]: images/GCP_integration.PNG
[dd_dashboard]: images/DD_Dashboard.PNG
[dd_monitors]: images/DD_Monitoring.PNG

[link1]:datadoghq.com
[link2]: https://docs.datadoghq.com/monitors/monitor_types/
