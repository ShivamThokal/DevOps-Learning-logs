# AWS CLI and IAM Users & Groups Practical

## 1. What is AWS CLI?

AWS CLI (Amazon Web Services Command Line Interface) is a tool that allows you to interact with AWS services using commands in a terminal instead of using only the AWS Management Console.

Using AWS CLI, you can:
- Create and manage S3 buckets.
- Upload and download files.
- Create and manage IAM users and groups.
- Launch and manage EC2 instances.
- Work with many other AWS services.

**Example:** Instead of opening the S3 console to create a bucket, you can use an AWS CLI command.

## 2. Install AWS CLI

### Option A: Install using Snap (Ubuntu)

```bash
sudo snap install aws-cli --classic
```

Check whether it is installed:

```bash
aws --version
```

### Option B: Install AWS CLI version 2 using AWS's official installer

For 64-bit Linux systems, AWS provides an official installer. Follow the current instructions in the AWS documentation:

[Installing or updating the latest version of the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

> **Note:** The Snap command is convenient on Ubuntu systems. If it is unavailable or you need the official AWS CLI v2 installation method, use AWS's installation guide.

## 3. Create IAM access keys for AWS CLI

AWS CLI needs credentials to identify which AWS account and IAM identity is making requests.

For this beginner lab, you can create an access key for an IAM user.

### Steps in AWS Console

1. Sign in to the AWS Management Console using an authorized administrative identity.
2. Search for **IAM** and open it.
3. Select **Users**.
4. Open the IAM user that you want to use with the CLI.
5. Open the **Security credentials** tab.
6. Find the **Access keys** section.
7. Select **Create access key**.
8. Choose the use case for the command line interface (CLI), if prompted.
9. Acknowledge the recommendation and create the access key.
10. Save the **Access key ID** and **Secret access key** securely.

> **Important:** The secret access key is shown only when the key is created. Download the CSV or store it securely at that time. Never share it, paste it into public code, or upload it to GitHub.

### Security best practice

For real projects, prefer temporary credentials through AWS IAM Identity Center or IAM roles instead of long-term IAM user access keys whenever possible. Do not create access keys for the AWS root user.

## 4. Configure AWS CLI

After installing AWS CLI and creating credentials, run:

```bash
aws configure
```

The CLI asks for four values:

```text
AWS Access Key ID [None]: YOUR_ACCESS_KEY_ID
AWS Secret Access Key [None]: YOUR_SECRET_ACCESS_KEY
Default region name [None]: ap-south-1
Default output format [None]: json
```

Explanation:

| Setting | Meaning | Example |
|---|---|---|
| Access Key ID | Identifies the access key | `AKIA...` |
| Secret Access Key | Secret part of the credentials | Keep this private |
| Default region | Region used when a command does not specify one | `ap-south-1` |
| Output format | Format used to display command results | `json` |

`ap-south-1` is the AWS Mumbai Region. Choose the Region where you want to work.

### Verify the configuration

Run:

```bash
aws sts get-caller-identity
```

This displays the AWS account and identity associated with the configured credentials.

You can also check the CLI version:

```bash
aws --version
```

> `aws configure` normally stores credentials in `~/.aws/credentials` and configuration settings in `~/.aws/config` on Linux. Protect these files because they may contain sensitive credentials.

## 5. Basic AWS S3 CLI commands

### A. Create an S3 bucket

```bash
aws s3 mb s3://cloudblitz-b82 --region ap-south-1
```

- `aws s3`: Uses the high-level S3 command interface.
- `mb`: Means make bucket.
- `s3://cloudblitz-b82`: The bucket name.
- `--region`: Specifies the AWS Region.

**Important:** S3 general purpose bucket names must be unique in the applicable global namespace. If the name is already taken, choose another name.

### B. Copy a file to an S3 bucket

```bash
aws s3 cp ./sample.txt s3://cloudblitz-b82/
```

This uploads `sample.txt` from the current local directory to the bucket.

### C. Copy an object from S3 to your computer

```bash
aws s3 cp s3://cloudblitz-b82/sample.txt ./sample.txt
```

### D. Copy a file from one S3 bucket to another

```bash
aws s3 cp s3://source-bucket/sample.txt s3://destination-bucket/
```

### E. List buckets

```bash
aws s3 ls
```

### F. List objects in a bucket

```bash
aws s3 ls s3://cloudblitz-b82/
```

### G. Remove an object

```bash
aws s3 rm s3://cloudblitz-b82/sample.txt
```

### H. Remove an empty bucket

```bash
aws s3 rb s3://cloudblitz-b82
```

The bucket must be empty before it can be removed. Use care when deleting data.

## 6. Understanding IAM users and groups

### IAM user

An IAM user is an identity in AWS that can be given permissions to access AWS resources.

Example:
- `user1`
- `user2`

Each user can have permissions assigned directly or receive permissions through an IAM group.

### IAM group

An IAM group is a collection of IAM users. You can attach permissions to the group so that all its members receive those permissions.

Example:

```text
             IAM Group
            Developers
             /      \
            /        \
        User 1      User 2
```

If a policy is attached to the `Developers` group, its permissions are available to both users in that group.

### Why use IAM groups?

- Easier permission management.
- Apply the same permissions to multiple users.
- Avoid assigning the same policy to every user individually.
- Manage access consistently when users join or leave a team.

> **Best practice:** Follow the principle of least privilege. Give users and groups only the permissions they need to do their work.

## 7. Practical task: Create two IAM users, create a group, and add both users to the group

### Objective

Create the following IAM structure:

```text
                 AWS IAM
                    |
              Developers Group
                 /       \
                /         \
          developer1   developer2
```

### Method 1: Using AWS Management Console

#### Step 1: Create the first IAM user

1. Open the AWS Management Console.
2. Search for **IAM**.
3. Select **Users**.
4. Select **Create user**.
5. Enter the username: `developer1`.
6. Choose whether the user needs AWS Management Console access. For a CLI-only lab, console access is not required.
7. Complete the wizard. You can add the user to a group after creating it.

#### Step 2: Create the second IAM user

Repeat the same process:

1. Select **Create user**.
2. Enter the username: `developer2`.
3. Configure console access only if required.
4. Create the user.

#### Step 3: Create an IAM group

1. In IAM, select **User groups**.
2. Select **Create group**.
3. Enter the group name: `Developers`.
4. Select `developer1` and `developer2` as users to add, if the wizard offers that option.
5. Attach an appropriate permissions policy if required for the lab.
6. Select **Create group**.

If you created the group without adding users, open the group and use **Add users** to add both users.

#### Step 4: Verify group membership

1. Open **IAM → User groups**.
2. Select `Developers`.
3. Open the **Users** section.
4. Confirm that `developer1` and `developer2` are listed.

**Expected result:** Both IAM users are members of the `Developers` group.

## 8. Practical task using AWS CLI

You can also create the users and group through the terminal.

> Run these commands using an AWS identity that has permission to manage IAM users, groups, and policies. Do not use a restricted developer identity for IAM administration.

### Step 1: Create the IAM group

```bash
aws iam create-group --group-name Developers
```

### Step 2: Create the first user

```bash
aws iam create-user --user-name developer1
```

### Step 3: Create the second user

```bash
aws iam create-user --user-name developer2
```

### Step 4: Add the first user to the group

```bash
aws iam add-user-to-group \
  --user-name developer1 \
  --group-name Developers
```

### Step 5: Add the second user to the group

```bash
aws iam add-user-to-group \
  --user-name developer2 \
  --group-name Developers
```

### Step 6: Verify the group

```bash
aws iam get-group --group-name Developers
```

The output includes the group details and its members.

You can also list all IAM users:

```bash
aws iam list-users
```

And list all IAM groups:

```bash
aws iam list-groups
```

### Optional: Attach a permissions policy to the group

Creating a group and adding users to it does **not** automatically give the users permissions to AWS services. Attach a suitable policy to the group.

For example, to give the group read-only access to S3:

```bash
aws iam attach-group-policy \
  --group-name Developers \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

This is an AWS-managed policy. It allows S3 read operations covered by that policy; it does not grant permission to create or delete buckets or upload objects.

To view policies attached to the group:

```bash
aws iam list-attached-group-policies --group-name Developers
```

> Choose permissions based on the task. Do not attach `AdministratorAccess` just to make a lab command work.

## 9. Optional: Create access keys for the two users using CLI

For a lab that specifically requires IAM user access keys, an administrator can create them:

```bash
aws iam create-access-key --user-name developer1
aws iam create-access-key --user-name developer2
```

The response contains an access key ID and secret access key. The secret is displayed only at creation time.

- Store each user's credentials securely.
- Do not use one user's access key for the other user.
- Do not put credentials in scripts, screenshots, or source control.
- Delete unused access keys when the lab is complete.

To list a user's access keys:

```bash
aws iam list-access-keys --user-name developer1
```

To deactivate an access key:

```bash
aws iam update-access-key \
  --user-name developer1 \
  --access-key-id ACCESS_KEY_ID \
  --status Inactive
```

To delete an access key:

```bash
aws iam delete-access-key \
  --user-name developer1 \
  --access-key-id ACCESS_KEY_ID
```

## 10. Important IAM and CLI points

- `aws configure` configures credentials and default settings for the current local CLI user.
- The permissions of the configured IAM identity determine which AWS commands can succeed.
- Creating an IAM user does not automatically give it permissions.
- Adding a user to a group gives it the permissions assigned to that group, subject to applicable policies and permission boundaries.
- IAM is a global AWS service; IAM users and groups are not created separately in each Region.
- Never share access keys or commit them to GitHub.
- Prefer IAM roles and temporary credentials for workloads and IAM Identity Center for human access when possible.

## 11. Quick revision: Commands

| Task | Command |
|---|---|
| Check AWS CLI version | `aws --version` |
| Configure CLI | `aws configure` |
| Verify identity | `aws sts get-caller-identity` |
| Create S3 bucket | `aws s3 mb s3://BUCKET-NAME --region REGION` |
| Upload/copy file to S3 | `aws s3 cp SOURCE s3://BUCKET-NAME/` |
| List buckets | `aws s3 ls` |
| Create IAM group | `aws iam create-group --group-name GROUP-NAME` |
| Create IAM user | `aws iam create-user --user-name USER-NAME` |
| Add user to group | `aws iam add-user-to-group --user-name USER-NAME --group-name GROUP-NAME` |
| View group members | `aws iam get-group --group-name GROUP-NAME` |

---

**Revision note:** AWS CLI and IAM console labels may change. Follow the current AWS documentation for production environments.

--- 
**Dated:** 15 December 2026