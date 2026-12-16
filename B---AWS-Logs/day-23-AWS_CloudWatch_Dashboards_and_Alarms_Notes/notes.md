# AWS CloudWatch – Dashboards and Alarms

## 1. Amazon CloudWatch

Amazon CloudWatch is an AWS monitoring and observability service used to monitor AWS resources, applications, and services.

- Monitors metrics such as CPU utilization, network traffic, disk activity, and status checks.
- Helps visualize resource performance using dashboards.
- Sends notifications or triggers configured actions when alarm conditions are met.
- Can monitor services such as EC2, EBS, EFS, and other AWS resources.

---

## 2. CloudWatch Dashboard

### What is a Dashboard?

A CloudWatch Dashboard is a customizable page that displays metrics from one or more AWS resources in a single place.

For example, an EC2 dashboard can display:

- CPU Utilization
- Network In
- Network Out
- Disk Read Operations
- Disk Write Operations
- Status Check Failed

You can add multiple widgets to monitor different metrics or services from one dashboard.

### Steps to Create a Dashboard

1. Open **Amazon CloudWatch** in the AWS Management Console.
2. From the left navigation pane, select **Dashboards**.
3. Click **Create dashboard**.
4. Enter a name for the dashboard.
5. Click **Add widget** (plus button).
6. Select **CloudWatch** as the data source.
7. Configure the widget:
   - **Data:** Metrics
   - **Preferred experience:** Metric console
   - **Widget type:** Choose the required visualization, such as Line, Number, or Bar.
8. Select the AWS service you want to monitor, such as **EC2**, **EBS**, or **EFS**.
9. Select the relevant metric category. For EC2, choose **Per-Instance Metrics**.
10. Select the required instance, or filter using its Instance ID.
11. Choose the metric you want to display, such as **CPUUtilization**, **NetworkIn**, or **NetworkOut**.
12. Add the widget to the dashboard and save the dashboard.

Repeat the process to add more widgets for other metrics or AWS resources.

> **Note:** A dashboard can contain multiple widgets, allowing you to monitor several metrics and resources together.

---

## 3. CloudWatch Alarm

### What is an Alarm?

A CloudWatch Alarm monitors a metric and changes its state when the configured condition is met.

An alarm can also perform an action when its state changes, depending on the action configured.

Examples:

- Send an SNS notification when EC2 CPU utilization crosses a threshold.
- Trigger an Auto Scaling action when a configured scaling policy is associated with the alarm.
- Monitor network traffic or other resource metrics against a threshold.

### Alarm States

| State | Meaning |
|---|---|
| **OK** | The metric has not breached the configured threshold. |
| **ALARM** | The configured alarm condition has been met. |
| **INSUFFICIENT_DATA** | CloudWatch does not have enough data to determine whether the metric is OK or in ALARM. |

**Common console symbols:**

- Tick/check mark – OK
- Warning triangle with `!` – ALARM
- Three dots / insufficient-data indicator – INSUFFICIENT_DATA

### Steps to Create an Alarm

1. Open **Amazon CloudWatch**.
2. From the left navigation pane, select **Alarms**.
3. Click **Create alarm**.
4. Click **Select metric**.
5. Choose the metric source:
   - Select **EC2**.
   - Choose **Per-Instance Metrics**.
   - Select the required instance and metric, for example **CPUUtilization**.
6. Click **Select metric** or **Next**, depending on the console screen.
7. Configure the metric and conditions:
   - **Statistic:** Choose an appropriate statistic, such as Average.
   - **Period:** Select the time interval over which the metric is evaluated.
   - **Threshold type:** Select Static for a fixed threshold.
   - **Condition:** Choose the comparison operator, such as Greater than, Greater than or equal to, or Lower than.
   - **Threshold value:** Enter the value that should trigger the alarm.
8. Configure the alarm action:
   - Select an available action, such as sending a notification through an SNS topic.
   - Configure an Auto Scaling action if the alarm is intended to work with an appropriate scaling policy.
9. Enter an alarm name and, optionally, a description.
10. Review the configuration and click **Create alarm**.

The alarm is now configured to monitor the selected metric.

> **Example:** Create an alarm for EC2 CPU utilization when the Average CPUUtilization is greater than 70% for the configured evaluation period. The alarm changes to ALARM if the condition is met.

---

## 4. Important Terms

| Term | Meaning |
|---|---|
| **Metric** | A time-ordered set of data points representing a resource or application measurement. |
| **Widget** | A visual component on a CloudWatch Dashboard that displays metrics or other information. |
| **Dashboard** | A customizable page containing multiple widgets. |
| **Alarm** | Monitors a metric and changes state when its configured condition is met. |
| **Period** | The length of time used to aggregate metric data for an evaluation. |
| **Threshold** | The value against which the metric is compared. |
| **Statistic** | The calculation applied to metric data, such as Average, Minimum, Maximum, or Sum. |
| **SNS** | Simple Notification Service; can deliver alarm notifications to configured subscribers. |

---

## 5. Dashboard vs Alarm

| CloudWatch Dashboard | CloudWatch Alarm |
|---|---|
| Used to visualize metrics. | Used to monitor a metric against a condition. |
| Displays information through widgets. | Changes state to OK, ALARM, or INSUFFICIENT_DATA. |
| Helps observe resource performance. | Can trigger configured notifications or actions. |
| Example: Display EC2 CPU and network metrics. | Example: Alert when EC2 CPU exceeds 70%. |

---

## 6. Billing Note

> **Important:** CloudWatch usage can incur charges. Pricing depends on the features and volume used.

Charges may apply to items such as:

- Custom metrics and metric usage beyond the applicable free tier.
- Dashboards, depending on the number and type of dashboards.
- Alarms, depending on alarm type and quantity.
- Logs ingestion, storage, and queries.
- API requests and other CloudWatch features.

Always check the current **Amazon CloudWatch pricing** page and your AWS Billing console before creating resources. Delete dashboards and alarms that you no longer need, and review log retention settings.

---

## 7. Quick Revision

- **CloudWatch:** AWS service used to monitor resources, applications, and services.
- **Dashboard:** Displays metrics using widgets.
- **Widget:** Displays a selected metric or visualization.
- **Alarm:** Monitors a metric against a configured condition.
- **OK:** Threshold has not been breached.
- **ALARM:** Alarm condition has been met.
- **INSUFFICIENT_DATA:** Not enough data is available to evaluate the alarm.
- **Period:** Time interval used for metric evaluation.
- **Threshold:** Value that the metric is compared against.
- **SNS:** Can send notifications when an alarm changes state.

### Practical Tasks

1. Create a CloudWatch dashboard for an EC2 instance.
2. Add CPU Utilization, Network In, and Network Out widgets.
3. Create an alarm for CPU utilization greater than 70%.
4. Configure an SNS notification action and test it.
5. Check the alarm history and observe its state changes.

--- 
**Dated:** 16 December 2026