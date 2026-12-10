# AWS IAM (Identity and Access Management) – Notes

## 📚 Table of Contents

1. [What is IAM?](#1-what-is-iam)
2. [Principle of Least Privilege](#2-principle-of-least-privilege)
3. [IAM Users](#3-iam-users)
4. [Steps to Create an IAM User](#4-steps-to-create-an-iam-user)
5. [IAM Permissions](#5-iam-permissions)
6. [Types of IAM Policies](#6-types-of-iam-policies)
   - [AWS Managed Policies](#61-aws-managed-policies)
   - [Customer Managed Policies](#62-customer-managed-policies)
   - [Inline Policies](#63-inline-policies)
7. [Important Differences](#7-important-differences)
8. [IAM Security Best Practices](#8-iam-security-best-practices)
9. [Quick Revision](#9-quick-revision)
10. [Homework](#10-homework)

---

# 1. What is IAM?

IAM stands for **Identity and Access Management**.

AWS IAM is a service that helps manage users, groups, roles, and permissions within an AWS account.

It controls:
- Who can access AWS resources.
- Which resources they can access.
- What actions they can perform.
- Under which conditions they can access resources.

### Example

Suppose an organization has three employees:

| User | Responsibility | Permission |
|---|---|---|
| Admin | Manages AWS infrastructure | Full administrative access |
| Developer | Develops applications | Access to EC2 and S3 as required |
| Tester | Tests applications | Limited access to specific resources |

Using IAM, we can assign different permissions to each user.

### Important IAM Components

| Component | Meaning |
|---|---|
| IAM User | Identity representing a person or application requiring long-term credentials |
| IAM Group | Collection of IAM users |
| IAM Role | Identity with permissions that can be assumed by trusted users or services |
| IAM Policy | Document defining permissions |
| IAM Identity Center | Service for centrally managing workforce access to AWS accounts and applications |

---

# 2. Principle of Least Privilege

AWS IAM follows the security principle called the **Principle of Least Privilege**.

It means:

> Give a user or service only the minimum permissions required to perform its assigned task.

It is not called the "least policy rule".

### Example

Suppose a developer only needs to view EC2 instances.

We should provide:
- Permission to view EC2 instances.
- No permission to delete EC2 instances.
- No permission to modify IAM users.
- No unnecessary access to S3 or other services.

This reduces security risks.

### Why is it important?

1. Prevents unauthorized access.
2. Reduces accidental deletion or modification of resources.
3. Improves account security.
4. Limits the damage caused by compromised credentials.
5. Helps maintain controlled access.

**Remember:** Never provide AdministratorAccess to every IAM user unless it is genuinely required.

---

# 3. IAM Users

An IAM User is an identity created within an AWS account.

It can have credentials and permissions to access AWS services.

### IAM User Credentials

An IAM user can have two types of credentials:

**1. Console Password**

- Used to log in to the AWS Management Console.
- Allows access through a web browser.
- Can be configured when creating a user.

**2. Access Keys**

- Used for programmatic access.
- Used with AWS CLI, SDKs, and APIs.
- Consist of an Access Key ID and Secret Access Key.

**Important:** Console access and programmatic access are separate. A user does not automatically need both.

---

# 4. Steps to Create an IAM User

Navigate to:

AWS Console → IAM → Users → Create user.

## Step 1: Specify User Details

Provide the following:

| Setting | Description |
|---|---|
| User Name | Name of the IAM user |
| Console Access | Enable if the user needs browser-based AWS access |
| Console Password | Set a password or allow an appropriate password setup process |

Example:

```text
Username: developer
Console Access: Enabled
Password: Set a custom password
```

**Note:** The exact console options may vary depending on the AWS console workflow.

## Step 2: Set Permissions

AWS provides different ways to assign permissions during user creation.

### Option 1: Add User to a Group

Add the IAM user to an existing IAM group.

Example:

```text
Group Name: Developers
Permissions: AmazonEC2ReadOnlyAccess
```

All users in that group inherit its attached permissions.

**Advantage:**
- Easier permission management.
- Multiple users can share the same permissions.
- Changes to group permissions apply to its members.

### Option 2: Copy Permissions

Copy the group memberships and permissions of an existing IAM user.

Example:

Suppose an existing user named `developer1` has certain group memberships.

When creating `developer2`, we can copy the existing user's permissions.

**Advantage:**
- Saves time when creating users with similar responsibilities.

**Note:** Copying permissions can reproduce excessive access. Always review the resulting permissions.

### Option 3: Attach Policies Directly to the User

Attach an IAM policy directly to an individual user.

Example:

```text
User: developer
Policy: AmazonEC2ReadOnlyAccess
```

**Advantage:**
- Useful when a user requires permissions that are not shared by their group.

**Disadvantage:**
- Managing permissions individually becomes difficult when an organization has many users.

### Step 3: Review and Create

1. Review the username.
2. Verify the console access settings.
3. Check the assigned permissions.
4. Add tags if required.
5. Click Create User.

The IAM user is now created.

---

# 5. IAM Permissions

Permissions determine which actions an IAM identity can perform on AWS resources.

For example:

An IAM user may be allowed to:
- View EC2 instances.
- Start EC2 instances.
- Stop EC2 instances.

But may not be allowed to:
- Delete EC2 instances.
- Create IAM users.
- Modify security policies.

### How are permissions assigned?

Permissions are generally assigned using IAM policies.

A policy defines:
- Effect: Allow or Deny.
- Action: What operation is allowed or denied.
- Resource: Which AWS resource is affected.
- Condition: Optional conditions under which the permission applies.

### Example of an IAM Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances"
      ],
      "Resource": "*"
    }
  ]
}
```

**Explanation:**

| Element | Meaning |
|---|---|
| Version | Policy language version |
| Effect | Allow or Deny |
| Action | AWS operation |
| Resource | Resource on which the action applies |
| Condition | Optional restrictions |

In this example, the policy allows the user to view EC2 instance information.

---

# 6. Types of IAM Policies

There are three important policy management types:

1. AWS Managed Policies.
2. Customer Managed Policies.
3. Inline Policies.

## 6.1 AWS Managed Policies

AWS Managed Policies are policies created and maintained by AWS.

They are ready-made policies that can be attached to IAM users, groups, or roles.

### Examples

| Policy | Purpose |
|---|---|
| AdministratorAccess | Provides broad administrative access |
| AmazonEC2ReadOnlyAccess | Provides read-only access to EC2 |
| AmazonS3FullAccess | Provides full access to S3 |
| IAMReadOnlyAccess | Provides read-only access to IAM |

### Characteristics

- Created and maintained by AWS.
- Can be reused across multiple IAM identities.
- AWS manages policy updates.
- Easy to attach and use.

**Example:**

Suppose a developer needs read-only access to EC2.

We can attach:

```text
AmazonEC2ReadOnlyAccess
```

No need to create a policy manually.

## 6.2 Customer Managed Policies

Customer Managed Policies are IAM policies created and managed by the AWS account owner.

They allow organizations to create custom permissions according to their requirements.

### Example

Suppose a developer needs:
- Read-only access to EC2.
- Access to view specific S3 buckets.
- No permission to delete resources.

We can create a custom policy with these permissions.

### Characteristics

- Created and managed by the customer.
- Can be reused across multiple users, groups, and roles.
- Can be edited and version-controlled.
- Provides flexibility in permission management.

### Example Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::my-company-bucket"
    }
  ]
}
```

This policy allows:
- Viewing EC2 instance information.
- Listing the specified S3 bucket.

It does not grant permission to delete EC2 instances or S3 objects.

## 6.3 Inline Policies

Inline Policies are policies embedded directly into a single IAM user, group, or role.

They are designed for permissions that are specifically associated with one identity.

### Characteristics

- Attached directly to one IAM identity.
- Have a one-to-one relationship with that identity.
- Cannot be independently reused across multiple identities.
- Deleted when the associated identity is deleted.
- Useful for specific permission requirements.

### Example

Suppose a particular IAM user requires permission to stop a specific EC2 instance.

We can create an inline policy directly for that user.

### Why use Inline Policies?

- For unique permissions.
- When a policy should remain tightly associated with one identity.
- For specific access requirements that are not shared.

**Important:** Inline policies are not a special permission category. They are simply another way to manage and attach IAM permissions.

For most reusable permissions, Customer Managed Policies are generally easier to maintain.

---

# 7. Important Differences

### AWS Managed vs Customer Managed vs Inline Policies

| Feature | AWS Managed | Customer Managed | Inline |
|---|---|---|---|
| Created by | AWS | Customer | Customer |
| Managed by | AWS | Customer | Customer |
| Reusable | Yes | Yes | No |
| Attached to | Users, Groups, Roles | Users, Groups, Roles | One identity |
| Customizable | No | Yes | Yes |
| Independent policy management | Yes | Yes | No |
| Best use | Standard permissions | Custom reusable permissions | Unique identity-specific permissions |

### Example to Understand All Three

Suppose an organization has 10 developers.

**AWS Managed Policy:**

Attach `AmazonEC2ReadOnlyAccess` to developers who need standard EC2 read-only permissions.

**Customer Managed Policy:**

Create a custom policy called `DeveloperCustomPolicy` and attach it to all 10 developers.

**Inline Policy:**

Give one specific developer an additional permission directly through an inline policy.

---

# 8. IAM Security Best Practices

1. Follow the Principle of Least Privilege.
2. Enable Multi-Factor Authentication (MFA).
3. Avoid using the AWS root account for daily activities.
4. Prefer IAM roles and temporary credentials over long-term access keys.
5. Avoid sharing IAM user credentials.
6. Regularly review IAM permissions.
7. Remove unused users and access keys.
8. Use IAM groups to manage permissions for multiple users.
9. Avoid unnecessary AdministratorAccess permissions.
10. Rotate credentials when required by your security policy.

### Important Industry Practice

For workforce access, AWS recommends using AWS IAM Identity Center and federated access where appropriate, rather than creating separate long-term IAM users for every employee.

IAM roles are generally preferred for applications running on AWS services such as EC2.

---

# 9. Quick Revision

<details>
<summary><strong>What is IAM?</strong></summary>

- IAM = Identity and Access Management.
- Controls access to AWS services and resources.
- Manages users, groups, roles, and policies.

</details>

<details>
<summary><strong>Principle of Least Privilege</strong></summary>

- Provide only the minimum permissions required.
- Avoid unnecessary administrative access.
- Reduces security risks.

</details>

<details>
<summary><strong>IAM User Creation</strong></summary>

1. IAM → Users → Create User.
2. Enter username.
3. Configure console access if required.
4. Set password.
5. Assign permissions.
6. Review and create.

</details>

<details>
<summary><strong>Three Ways to Assign Permissions</strong></summary>

1. Add user to a group.
2. Copy permissions from an existing user.
3. Attach policies directly to the user.

</details>

<details>
<summary><strong>Types of IAM Policies</strong></summary>

- AWS Managed Policy = Created and maintained by AWS.
- Customer Managed Policy = Created and maintained by the AWS account owner.
- Inline Policy = Embedded directly into a single IAM identity.

</details>

<details>
<summary><strong>Important Differences</strong></summary>

- AWS Managed = Ready-made and reusable.
- Customer Managed = Customizable and reusable.
- Inline = Identity-specific and not independently reusable.

</details>

---

# 10. Homework

### Practical Tasks

1. Create an IAM user named `developer`.
2. Enable AWS Management Console access.
3. Create an IAM group named `Developers`.
4. Attach `AmazonEC2ReadOnlyAccess` to the group.
5. Add the developer user to the group.
6. Log in using the developer credentials.
7. Verify whether the user can view EC2 instances.
8. Check whether the user can terminate EC2 instances.
9. Create a Customer Managed Policy with EC2 read-only permissions.
10. Create an Inline Policy for a specific user and compare its behavior with the other policy types.

### Questions

1. What is the Principle of Least Privilege?
2. What is the difference between an IAM user and an IAM role?
3. What is the difference between an IAM user and an IAM group?
4. What are AWS Managed Policies?
5. What are Customer Managed Policies?
6. Why do we use Inline Policies?
7. Can one Customer Managed Policy be attached to multiple users?
8. Why is MFA important?
9. Why should we avoid using the root account for daily activities?

---

# Final Summary

AWS IAM is used to manage identities and permissions securely.

The most important concepts are:

- IAM User = Represents an identity.
- IAM Group = Collection of IAM users.
- IAM Role = Assumable identity with permissions.
- IAM Policy = Defines permissions.
- Least Privilege = Grant only the permissions required.
- AWS Managed Policy = Created and maintained by AWS.
- Customer Managed Policy = Created and maintained by the customer.
- Inline Policy = Embedded directly into one IAM identity.

**Remember:** IAM controls who can access AWS resources, what actions they can perform, and under which conditions they can perform those actions.

---
**Dated:** 10 December 2026