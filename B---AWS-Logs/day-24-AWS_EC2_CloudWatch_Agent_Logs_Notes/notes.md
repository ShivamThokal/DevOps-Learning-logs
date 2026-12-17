# Send EC2 Instance Logs to Amazon CloudWatch

## 1. What is the purpose?

The **Amazon CloudWatch Agent** collects configured log files and system-level metrics from an EC2 instance and sends them to Amazon CloudWatch.

Examples of Linux log files include:

- `/var/log/syslog`
- `/var/log/auth.log`
- Application-specific log files

Once sent, you can view and search the logs in **CloudWatch Logs**. You can also create metric filters and alarms based on log data.

> CloudWatch does not automatically collect every log file from EC2. You must configure the CloudWatch Agent to collect the files you need.

---

## 2. Create an IAM role for the EC2 instance

The EC2 instance needs permission to publish log data to CloudWatch.

### Steps

1. Open **IAM → Roles → Create role**.
2. Under Trusted entity type, select **AWS service**.
3. Select **EC2** as the use case.
4. On the permissions page, search for and attach `CloudWatchAgentServerPolicy`.
5. Name the role `cw-role` (or another name you prefer).
6. Review the settings and choose **Create role**.

### Which policy should you use?

- **CloudWatchAgentServerPolicy**: commonly used by the agent to publish logs and metrics to CloudWatch. This is normally the policy needed on the EC2 instance.
- **CloudWatchAgentAdminPolicy**: provides additional permissions for managing agent configuration, including certain Systems Manager Parameter Store operations. It is not normally required just to send logs from EC2.
- **AdministratorAccess**: do not attach this for this task. It grants broad permissions and is unnecessary.

Follow the principle of least privilege: give the instance only the permissions it needs.

---

## 3. Attach the IAM role to the EC2 instance

1. Open **EC2 → Instances**.
2. Select the EC2 instance that will send logs.
3. Choose **Actions → Security → Modify IAM role**.
4. Select `cw-role`.
5. Choose **Update IAM role**.

The instance can now use the role's permissions without storing AWS access keys on the server.

---

## 4. Connect to the EC2 instance

Connect to your Ubuntu EC2 instance using SSH or EC2 Instance Connect.

Update package information:

```bash
sudo apt update
```

The following installation commands are for **Ubuntu on 64-bit x86 (amd64)**. Use the appropriate AWS package for a different operating system or CPU architecture.

---

## 5. Download and install the CloudWatch Agent

Download the Debian package:

```bash
wget https://amazoncloudwatch-agent.s3.amazonaws.com/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb
```

Install it:

```bash
sudo dpkg -i -E ./amazon-cloudwatch-agent.deb
```

`dpkg -i` installs the `.deb` package; it does not simply extract it.

If the installation reports missing dependencies, run:

```bash
sudo apt-get install -f
```

The agent's files are installed under:

```text
/opt/aws/amazon-cloudwatch-agent/
```

---

## 6. Configure the CloudWatch Agent

Run the configuration wizard:

```bash
cd /opt/aws/amazon-cloudwatch-agent/bin
sudo ./amazon-cloudwatch-agent-config-wizard
```

The wizard asks what you want to collect. Your answers may include:

- Operating system and architecture
- CPU, memory, disk, and other system metrics
- Which log files to monitor
- Log group and log stream naming preferences
- Whether to store the configuration in Systems Manager Parameter Store

Choose the log files you want to send to CloudWatch. For example, you may configure `/var/log/syslog` or an application log file.

### Configuration file

The wizard generates a JSON configuration file. Note the exact path where it saves the file.

For the command below, the example assumes it is saved as:

```text
/opt/aws/amazon-cloudwatch-agent/bin/config.json
```

If the wizard saves it somewhere else, replace the path in the command with the actual path.

---

## 7. Load the configuration and start the agent

Run:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config \
  -m ec2 \
  -s \
  -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json
```

What the options mean:

| Option | Meaning |
|---|---|
| `-a fetch-config` | Loads the agent configuration |
| `-m ec2` | Identifies the environment as an EC2 instance |
| `-s` | Starts the agent after loading the configuration |
| `-c file:...` | Reads the configuration from the specified local file |

If you chose Systems Manager Parameter Store in the wizard instead of a local file, use the appropriate `ssm:` configuration reference and ensure the instance role has the required Parameter Store permissions.

---

## 8. Check the service status

Check whether the agent is running:

```bash
sudo systemctl status amazon-cloudwatch-agent
```

If it is not running, start it:

```bash
sudo systemctl start amazon-cloudwatch-agent
```

After changing the configuration, restart it:

```bash
sudo systemctl restart amazon-cloudwatch-agent
```

To start it automatically after a server reboot:

```bash
sudo systemctl enable amazon-cloudwatch-agent
```

You can also check the agent's status using:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```

---

## 9. View the logs in AWS CloudWatch

1. Open the **CloudWatch** service in the AWS Management Console.
2. In the navigation pane, open **Logs → Log groups** (the console may label this area **Log management**).
3. Find the log group name configured in the agent wizard.
4. Open the log group.
5. Open a log stream to view the events sent by your EC2 instance.

The log group name is determined by your agent configuration. It may be a name such as `/var/log/syslog` or a custom application log group.

> Make sure you are viewing CloudWatch in the same AWS Region where the EC2 instance is running, unless your configuration intentionally sends logs to another Region.

---

## 10. Troubleshooting

If logs do not appear in CloudWatch, check:

1. **IAM role** — confirm the EC2 instance has `cw-role` attached and it includes `CloudWatchAgentServerPolicy`.
2. **Agent status** — run `sudo systemctl status amazon-cloudwatch-agent`.
3. **Configuration path** — confirm the `config.json` path in the `fetch-config` command is correct.
4. **Log file path** — confirm the configured file exists and the agent can read it.
5. **Region** — check the configured Region and the Region selected in the CloudWatch console.
6. **Network access** — the instance needs outbound connectivity to the CloudWatch Logs endpoint, through internet/NAT access or a correctly configured VPC interface endpoint.
7. **Agent logs** — inspect the agent's own log file:

```bash
sudo tail -n 100 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```

Also confirm that the application is writing new entries to the file being monitored.

---

## 11. Important points to remember

- **IAM role** gives the EC2 instance permission to access AWS services.
- **CloudWatch Agent** runs inside the EC2 instance and collects the configured logs and metrics.
- **CloudWatch Logs** stores and displays the log data.
- The agent collects only the files and metrics specified in its configuration.
- Do not use `AdministratorAccess` for this task; prefer `CloudWatchAgentServerPolicy` or a narrower custom policy.
- CloudWatch pricing depends on usage, including log ingestion, storage, queries, metrics, and other features.

---

## 12. Quick revision

| Component | Purpose |
|---|---|
| IAM role | Gives the EC2 instance AWS permissions |
| `CloudWatchAgentServerPolicy` | Allows the agent to publish monitoring data |
| CloudWatch Agent | Collects configured logs and system metrics |
| Agent configuration JSON | Defines which logs and metrics to collect |
| CloudWatch Logs | Stores and lets you view log events |
| Log group | Organizes related log streams |
| Log stream | Contains log events from a source, such as an EC2 instance |

### Interview questions and answers

**1. What is the CloudWatch Agent?**  
It is software installed on an EC2 instance or another supported server to collect configured logs and system metrics and send them to CloudWatch.

**2. Why do we attach an IAM role to an EC2 instance?**  
The role provides temporary AWS credentials and permissions to the instance, so applications and agents can access AWS services without hard-coded access keys.

**3. Which IAM policy is commonly used by the CloudWatch Agent?**  
`CloudWatchAgentServerPolicy` is commonly used to allow the agent to publish logs and metrics.

**4. Does CloudWatch automatically collect every log file from EC2?**  
No. You must install and configure the CloudWatch Agent and specify the log files to collect.

**5. What is a CloudWatch log group?**  
A log group is a container that organizes log streams which share a common purpose or application.

**6. What is a log stream?**  
A log stream is a sequence of log events from one source, such as an EC2 instance or application.

**7. How can you check whether the CloudWatch Agent is running?**  
Use `sudo systemctl status amazon-cloudwatch-agent` or the agent control command with `-a status`.

**8. What should you check if logs are not appearing?**  
Check the IAM role and permissions, agent status, configuration file, log file path, Region, network connectivity, and agent log file.

---

## 13. Official AWS documentation

- [Install the CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Agent.html)
- [Configure the CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-Configuration-File-Details.html)
- [CloudWatch Agent permissions](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/permissions-reference-CWAgent.html)
- [CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)

---
**Dated:** 17 December 2026