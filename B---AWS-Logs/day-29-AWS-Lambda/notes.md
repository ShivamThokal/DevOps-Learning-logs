import pypandoc

md = r"""# AWS Lambda

## 1. What is AWS Lambda?

**AWS Lambda is a serverless compute service provided by AWS.** It lets you run code without provisioning or managing servers.

You upload your code as a Lambda function, configure its runtime and permissions, and AWS runs it when the function is invoked by an event or request.

### What does serverless mean?

Serverless does **not** mean that there are no servers. Servers are still used, but AWS manages the underlying infrastructure for you.

AWS takes care of tasks such as:
- Provisioning and managing the compute infrastructure.
- Running the function when it is invoked.
- Scaling execution capacity based on incoming requests.
- Managing the underlying operating system and runtime environment.

You mainly focus on writing and maintaining your application code.

> Lambda is not mainly used just for testing backends. It is commonly used to build backend APIs, automate cloud operations, process files, respond to events, and run scheduled tasks.

## 2. How AWS Lambda Works

1. Create a Lambda function and upload or write the code.
2. Configure the runtime, such as Python or Node.js.
3. Configure an execution role that gives the function permission to access required AWS services.
4. Configure a trigger or invoke the function directly.
5. Lambda executes the handler function.
6. The function returns a result or performs the requested operation.
7. Logs and errors can be inspected in Amazon CloudWatch Logs.

### Important terms

| Term | Meaning |
|---|---|
| Function | The code and configuration that Lambda executes |
| Runtime | The language environment, such as Python |
| Handler | The function Lambda calls when the function is invoked |
| Event | Input data passed to the Lambda function |
| Context | Information about the current invocation and execution environment |
| Trigger | An event source that invokes the Lambda function |
| Execution role | IAM role that defines what AWS resources the function can access |
| CloudWatch Logs | Service used to view function logs |

## 3. Advantages of AWS Lambda

1. **No server management:** AWS manages the underlying infrastructure.
2. **Automatic scaling:** Lambda can scale the number of function executions based on demand.
3. **Pay for usage:** You are generally charged based on requests and execution duration, subject to the pricing model and free-tier allowances.
4. **Event-driven:** Functions can run in response to events from services such as S3, API Gateway, EventBridge, and SQS.
5. **Multiple runtimes:** Supports languages such as Python, Node.js, Java, and others.
6. **AWS integration:** Can work with services such as EC2, S3, DynamoDB, and CloudWatch through APIs and permissions.
7. **Good for automation:** Useful for scheduled jobs and automated cloud operations.

## 4. Disadvantages / Limitations of AWS Lambda

1. **Execution time limit:** A single invocation can run for a maximum of 15 minutes.
2. **Cold starts:** A function that has not been used recently may take additional time to initialize.
3. **Stateless execution model:** Do not rely on local memory or temporary files to persist between separate invocations. Store persistent data in an external service such as S3 or a database.
4. **Resource limits:** Memory, temporary storage, concurrency, and other settings have service limits.
5. **Debugging can be harder:** Distributed, event-driven workflows may involve multiple services and logs.
6. **Vendor dependency:** Code that relies heavily on AWS-specific services can be harder to move to another cloud provider.
7. **Not suitable for every workload:** Long-running processes or applications requiring continuously running processes may be better suited to other compute services.

## 5. Common Use Cases

- **Backend APIs:** Run backend logic when an API Gateway endpoint receives a request.
- **S3 automation:** Process an image or document after it is uploaded to an S3 bucket.
- **Cloud automation:** Start, stop, or manage AWS resources using SDKs such as Boto3.
- **Scheduled tasks:** Run a function at a particular time using Amazon EventBridge Scheduler.
- **Database operations:** Respond to database or stream events.
- **Notifications:** Process messages from SQS or events from other AWS services.

## 6. Practical: Create a Lambda Function

### Step 1: Open AWS Lambda

1. Sign in to the AWS Management Console.
2. Search for **Lambda**.
3. Open the Lambda service.
4. Click **Create function**.

### Step 2: Configure the function

1. Select **Author from scratch**.
2. Enter a function name, for example `create-ec2-instance`.
3. Select a runtime, for example **Python** (choose a currently supported Python version).
4. Under permissions, choose an existing execution role or create a new role with basic Lambda logging permissions.
5. Click **Create function**.

### Step 3: Write the code

After the function is created:

1. Open the **Code** tab.
2. Find the code editor.
3. Write or paste your Python code.
4. Click **Deploy** to save the updated code.

## 7. Practical: Create an EC2 Instance Using Lambda and Boto3

The following example uses AWS SDK for Python (**Boto3**) to request the creation of an EC2 instance.

### Python code

```python
import boto3

# Create an EC2 client in the required AWS Region
ec2 = boto3.client('ec2', region_name='ap-southeast-2')

def lambda_handler(event, context):

    response = ec2.run_instances(
        ImageId='ami-REPLACE_WITH_VALID_AMI_ID',
        InstanceType='t2.micro',
        MinCount=1,
        MaxCount=1
    )

    instance_id = response['Instances'][0]['InstanceId']

    print("EC2 Instance Created Successfully!")
    print("Instance ID:", instance_id)

    return {
        "statusCode": 200,
        "body": f"EC2 Instance Created Successfully! Instance ID: {instance_id}"
    }
```

### Explanation of the code

| Code | Explanation |
|---|---|
| `import boto3` | Imports the AWS SDK for Python |
| `boto3.client('ec2', ...)` | Creates an EC2 service client |
| `region_name` | Specifies the AWS Region in which to make the request |
| `lambda_handler(event, context)` | Handler function that AWS Lambda invokes |
| `event` | Contains input data passed to the function |
| `context` | Contains information about the current invocation |
| `ec2.run_instances()` | Requests AWS to launch EC2 instance(s) |
| `ImageId` | Specifies the AMI used to launch the instance |
| `InstanceType` | Specifies the instance size, such as `t2.micro` |
| `MinCount` | Minimum number of instances to launch |
| `MaxCount` | Maximum number of instances to launch |
| `response['Instances'][0]['InstanceId']` | Retrieves the ID of the first instance in the response |

### Important corrections before running the code

**1. Check the AWS Region and AMI ID**

Your example uses:

```python
region_name='ap-southeast-2'
```

This is the Asia Pacific (Sydney) Region. An AMI ID is Region-specific. You must use an AMI that exists in `ap-southeast-2`; an AMI ID from another Region will not work.

Find a suitable AMI in the EC2 console:
1. Switch the AWS Console to `ap-southeast-2`.
2. Open **EC2 → AMIs** or use **Launch instance** to find a suitable image.
3. Copy its AMI ID.
4. Confirm that it is available in the selected Region and is compatible with your chosen instance type.

**2. Configure IAM permissions**

The Lambda execution role must allow the function to launch EC2 instances.

For this example, the role needs the `ec2:RunInstances` permission and any additional permissions required by the launch configuration. For example, using a key pair, security group, subnet, or IAM instance profile may require additional permissions.

Attach the required permissions to the Lambda execution role. Follow least-privilege access: restrict permissions to the resources and actions the function actually needs.

The basic Lambda logging policy, such as `AWSLambdaBasicExecutionRole`, allows writing logs to CloudWatch, but it does **not** grant permission to launch EC2 instances.

**3. Configure the Lambda timeout**

Lambda's default timeout may be too short for some operations. Under **Configuration → General configuration → Edit**, set a suitable timeout for the task. The maximum is 15 minutes.

**4. Boto3 availability**

Boto3 is included in the standard AWS Lambda Python runtime. For this basic example, you normally do not need to install it separately.

**5. Avoid launching duplicate instances**

Every time you invoke this function, it can request another EC2 instance. Add safeguards before connecting it to a repeated trigger or production workflow.

## 8. Test the Lambda Function

1. Open your Lambda function.
2. Go to the **Test** tab.
3. Click **Create new event**.
4. Enter an event name, such as `test-create-ec2`.
5. Use an empty JSON event:

```json
{}
```

6. Save the test event.
7. Click **Test**.
8. Check the execution result and logs.
9. Open **EC2 → Instances** in the same Region to verify whether the instance was launched.

The function's successful response means the EC2 launch request was accepted. Check the EC2 instance state separately to confirm that the instance has reached `running`.

## 9. Common Errors

| Error | Possible reason | What to check |
|---|---|---|
| `UnauthorizedOperation` | Lambda role lacks required EC2 permissions | IAM execution role and policies |
| `InvalidAMIID.NotFound` | AMI does not exist in the selected Region or is unavailable | AMI ID and Region |
| `InvalidParameterCombination` | Instance type and AMI configuration are incompatible, or capacity/availability constraints apply | Instance type, AMI architecture, and Region |
| `InstanceLimitExceeded` | Account has reached an EC2 instance quota | EC2 quotas |
| `InsufficientInstanceCapacity` | AWS currently lacks capacity for the requested instance configuration | Try another supported instance type or Availability Zone |
| `Task timed out` | Function exceeded its configured timeout | Lambda timeout and operation duration |

## 10. Important Points to Remember

- AWS Lambda is a serverless compute service.
- Serverless means AWS manages the underlying servers, not that servers do not exist.
- Lambda executes code in response to events or direct invocations.
- The handler is the entry point for a Lambda invocation.
- The execution role controls which AWS services and resources Lambda can access.
- Boto3 allows Python code to interact with AWS services.
- Lambda has a maximum execution duration of 15 minutes per invocation.
- CloudWatch Logs helps troubleshoot execution and permission errors.
- A Lambda function can create an EC2 instance, but it needs the correct IAM permissions, Region, AMI, and instance configuration.

## Practice Questions

1. What is AWS Lambda?
2. What does serverless mean?
3. Explain how AWS Lambda works.
4. What are the advantages and disadvantages of Lambda?
5. What is a Lambda function handler?
6. What are `event` and `context` in a Lambda handler?
7. What is an execution role?
8. What is Boto3?
9. Why does Lambda need IAM permissions to create an EC2 instance?
10. Why must an AMI ID belong to the same Region as the EC2 launch request?
11. What is a cold start?
12. What is the maximum execution time of a Lambda function?

---
**Dated:** 29 December 2026