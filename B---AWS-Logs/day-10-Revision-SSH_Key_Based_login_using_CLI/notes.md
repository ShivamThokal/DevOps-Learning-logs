## 1. Hypervisor

A **hypervisor** is software or firmware that creates and manages virtual machines (VMs) on a physical machine. It allocates resources such as CPU, RAM, storage, and networking to virtual machines.

### Popular hypervisors

| Hypervisor | Description |
|---|---|
| KVM | Kernel-based Virtual Machine; Linux kernel virtualization technology |
| VMware | Virtualization products used for desktops, servers, and data centres |
| Hyper-V | Microsoft's virtualization technology |

### Types of hypervisors

**Type 1 – Bare-metal hypervisor**
- Runs directly on physical hardware.
- Commonly used in servers and data centres.
- Examples: VMware ESXi, Microsoft Hyper-V, KVM.

**Type 2 – Hosted hypervisor**
- Runs as an application on top of an existing operating system.
- Commonly used for local development and learning.
- Examples: Oracle VirtualBox, VMware Workstation.

> Note: KVM is generally classified as a Type 1 hypervisor because it uses the Linux kernel to run virtual machines, although it operates within a Linux host environment.

---

## 2. SSH (Secure Shell)

SSH is a network protocol used to securely access and manage remote machines over an unsecured network. It encrypts communication between the SSH client and server.

- **Default port:** TCP 22
- **Common uses:** Remote server administration, command execution, and secure file transfer using SCP or SFTP.
- **Authentication:** Password-based or public-key-based.

Connect to a remote machine:

```bash
ssh username@server-ip
```

Example:

```bash
ssh ubuntu@192.168.1.10
```

> **Correction:** SSH is not a protocol for securely using unsecured websites. HTTPS is commonly used to secure communication between a browser and a website. SSH is primarily used for secure remote access and administration.

---

## 3. Nginx – Web Server and Reverse Proxy

Nginx is a web server that can also function as a reverse proxy, load balancer, and HTTP cache.

### What is a reverse proxy?

A reverse proxy receives requests from clients and forwards them to the appropriate backend server.

```text
             Client / Browser
                    |
                    v
              Nginx Proxy
               Port 80/443
                    |
             ----------------
             |              |
             v              v
         Node.js App    Python App
         Port 3000      Port 8000
```

### Benefits
- Routes requests to different backend applications.
- Hides backend server details from clients.
- Supports SSL/TLS termination.
- Can distribute traffic across multiple backend servers.
- Can improve application security and performance.

---

## 4. Creating Users in Ubuntu

Ubuntu provides two commonly used commands for creating users:

- `adduser` – interactive, user-friendly command.
- `useradd` – lower-level command with options for configuring users.

### Using `adduser`

```bash
sudo adduser user1
```

This creates a user and normally prompts for a password and other details.

To create a user without setting a password:

```bash
sudo adduser --disabled-password user1
```

- `--disabled-password` disables password-based authentication for the account.
- The user can still authenticate using SSH keys if SSH is configured correctly.
- This does not automatically grant sudo privileges.

### Using `useradd`

```bash
sudo useradd -m user1
```

| Option | Meaning |
|---|---|
| `-m` | Creates the user's home directory |
| `-s` | Specifies the login shell |
| `-d` | Specifies the home directory |

Example:

```bash
sudo useradd -m -s /bin/bash user1
```

**Important correction:** `useradd` does not support Ubuntu's `--disabled-password` option.

To lock the password for a user created with `useradd`:

```bash
sudo passwd -l user1
```

This locks password authentication for the account. It does not necessarily prevent SSH public-key authentication.

---

## 5. SSH Key-Based Login Using CLI

SSH supports key-based authentication using a pair of cryptographic keys. This is a common way to log in to Linux servers without entering the account password each time.

### Step 1: Create a user without password-based authentication

Using `adduser`:

```bash
sudo adduser --disabled-password user1
```

Using `useradd`:

```bash
sudo useradd -m -s /bin/bash user1
sudo passwd -l user1
```

**Note:** `useradd` does not have a `--disabled-password` option. The `passwd -l` command locks the user's password. Test the intended SSH authentication method before disabling any other login method.

### Step 2: Generate an SSH key pair on the client machine

Run:

```bash
ssh-keygen -t ed25519
```

You can optionally add a comment:

```bash
ssh-keygen -t ed25519 -C "user1"
```

The keys are normally stored in:

```text
/home/<username>/.ssh/
```

Example:

```text
/home/<username>/.ssh/
├── id_ed25519       # Private key
└── id_ed25519.pub   # Public key
```

| Key | Purpose |
|---|---|
| Private key (`id_ed25519`) | Stays securely on the client machine. Never share it. |
| Public key (`id_ed25519.pub`) | Installed on the remote server to authorize login. |

The `.pub` extension identifies the public key file.

### Step 3: Copy the public key to the remote server

The public key must be added to the remote account's `authorized_keys` file.

For a normal user:

```text
/home/user1/.ssh/authorized_keys
```

For the root account:

```text
/root/.ssh/authorized_keys
```

**Important:** Do not paste the public key directly into the `.ssh` directory. Add it as a line inside the `authorized_keys` file. Root login should generally be avoided unless there is a specific administrative requirement.

#### Option A: Use `ssh-copy-id` (recommended)

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub user1@server-ip
```

This copies the public key to the remote user's `authorized_keys` file. The remote account must be reachable and the command must be able to authenticate for the initial setup.

#### Option B: Add the key manually

On the remote server, create the SSH directory for the target user and set ownership and permissions:

```bash
sudo mkdir -p /home/user1/.ssh
sudo chown user1:user1 /home/user1/.ssh
sudo chmod 700 /home/user1/.ssh
```

Append the public key (the complete single-line contents of `id_ed25519.pub`) to:

```text
/home/user1/.ssh/authorized_keys
```

Then set permissions:

```bash
sudo chown user1:user1 /home/user1/.ssh/authorized_keys
sudo chmod 600 /home/user1/.ssh/authorized_keys
```

For root, use `/root/.ssh/authorized_keys` and ensure the directory and file are owned by root with restrictive permissions.

### Step 4: Log in using the private key

From the client machine:

```bash
ssh -i ~/.ssh/id_ed25519 user1@server-ip
```

The SSH client uses the private key to prove its identity. The server checks it against the public key stored in `authorized_keys`.

### SSH security reminders

- Never share your private key.
- Never upload private keys to GitHub.
- Consider protecting the private key with a passphrase.
- Install only trusted public keys on servers.
- SSH key authentication and sudo privileges are separate. A user does not automatically receive sudo access just because they can log in using an SSH key.

---

## 6. Giving a User Sudo Permission

The `sudo` command allows authorized users to execute commands with elevated privileges.

### Method 1: Add the user to the sudo group (recommended)

On Ubuntu:

```bash
sudo usermod -aG sudo user1
```

| Option | Meaning |
|---|---|
| `usermod` | Modifies an existing user |
| `-a` | Appends the group without replacing existing supplementary groups |
| `-G` | Specifies supplementary groups |
| `sudo` | Ubuntu group that grants sudo privileges |

Verify group membership:

```bash
groups user1
```

The user may need to log out and log in again for the new group membership to take effect.

### Method 2: Configure sudoers

The main sudoers configuration file is:

```text
/etc/sudoers
```

Edit it safely using:

```bash
sudo visudo
```

`visudo` checks the syntax before saving, helping prevent configuration errors that could break sudo access.

A passwordless sudo rule for a user is:

```text
user1 ALL=(ALL:ALL) NOPASSWD: ALL
```

| Component | Meaning |
|---|---|
| `user1` | Username |
| `ALL` | Applies on all hosts |
| `(ALL:ALL)` | May run commands as any user and group |
| `NOPASSWD` | Does not require a password for matching commands |
| `ALL` | Allows all commands |

### Better practice: Use a separate sudoers file

Instead of editing the main file directly:

```bash
sudo visudo -f /etc/sudoers.d/user1
```

Add:

```text
user1 ALL=(ALL:ALL) NOPASSWD: ALL
```

**Security note:** `NOPASSWD: ALL` grants passwordless access to all sudo commands. Use it only when required. For most users, adding them to the Ubuntu `sudo` group is preferable.

---

## 7. Why Use AWS When Multiple Cloud Providers Are Available?

Several cloud providers are available, including Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP).

### Why learn or use AWS?

| Reason | Explanation |
|---|---|
| Broad service portfolio | Provides services for compute, storage, networking, databases, AI/ML, and security. |
| Global infrastructure | Offers Regions and Availability Zones across the world. |
| Scalability | Resources can be scaled according to application requirements. |
| DevOps capabilities | Supports CI/CD, infrastructure automation, containers, and monitoring. |
| Learning resources | Provides official documentation, tutorials, and hands-on learning resources. |
| Industry adoption | AWS skills are useful across many software and cloud engineering roles. |

### Examples of AWS services

| Service | Purpose |
|---|---|
| EC2 | Virtual servers (compute) |
| S3 | Object storage |
| EBS | Block storage for EC2 |
| EFS | Shared file storage |
| VPC | Virtual networking |
| IAM | Identity and access management |
| RDS | Managed relational databases |
| Lambda | Serverless computing |
| CloudWatch | Monitoring and logging |

### Is AWS always better than other cloud providers?

No. The right cloud platform depends on the project's technical requirements, existing infrastructure, budget, team expertise, and business needs.

| Provider | Common strengths |
|---|---|
| AWS | Broad cloud service ecosystem and mature infrastructure |
| Azure | Strong integration with Microsoft technologies and enterprise environments |
| GCP | Strong data analytics, Kubernetes, and AI/ML ecosystem |

**Conclusion:** Learning AWS provides practical cloud infrastructure knowledge. Understanding cloud concepts such as compute, storage, networking, identity, and scaling also makes it easier to work with Azure, GCP, or other providers.

---

## Quick Revision

<details>
<summary><strong>1. Hypervisor</strong></summary>

- A hypervisor creates and manages virtual machines.
- Type 1: Runs directly on hardware.
- Type 2: Runs on top of an existing operating system.
- Examples: KVM, VMware ESXi, Hyper-V, VirtualBox.

</details>

<details>
<summary><strong>2. SSH</strong></summary>

- SSH = Secure Shell.
- Used for secure remote access.
- Default port: TCP 22.
- Encrypts communication.
- Supports password and public-key authentication.

</details>

<details>
<summary><strong>3. Nginx</strong></summary>

- Web server and reverse proxy.
- Routes requests to backend applications.
- Supports load balancing and SSL/TLS termination.

</details>

<details>
<summary><strong>4. User creation</strong></summary>

```bash
sudo adduser user1
sudo adduser --disabled-password user1
sudo useradd -m -s /bin/bash user1
sudo passwd -l user1
```

- `adduser`: User-friendly command.
- `useradd`: Lower-level user creation command.
- `-m`: Creates a home directory.
- `passwd -l`: Locks the account password.

</details>

<details>
<summary><strong>5. SSH key-based login</strong></summary>

```bash
ssh-keygen -t ed25519
ssh-copy-id -i ~/.ssh/id_ed25519.pub user1@server-ip
ssh -i ~/.ssh/id_ed25519 user1@server-ip
```

- Private key: Keep secure on the client.
- Public key: Add to the remote user's `~/.ssh/authorized_keys`.
- `.pub`: Identifies the public key file.
- Never share the private key.

</details>

<details>
<summary><strong>6. Sudo permission</strong></summary>

```bash
sudo usermod -aG sudo user1
sudo visudo
```

Passwordless sudo rule:

```text
user1 ALL=(ALL:ALL) NOPASSWD: ALL
```

</details>

<details>
<summary><strong>7. AWS services</strong></summary>

- EC2: Compute.
- S3: Object storage.
- EBS: Block storage.
- EFS: Shared file storage.
- VPC: Networking.
- IAM: Access management.
- CloudWatch: Monitoring.

</details>

---

## Practice Commands

```bash
# Check user information
id user1

# Check user groups
groups user1

# Create a user with a home directory
sudo useradd -m user2

# Lock a user's password
sudo passwd -l user2

# Generate an SSH key
ssh-keygen -t ed25519

# Check SSH directory
ls -la ~/.ssh/

# Copy a public key to a remote user
ssh-copy-id -i ~/.ssh/id_ed25519.pub user1@server-ip

# Connect using an SSH private key
ssh -i ~/.ssh/id_ed25519 user1@server-ip

# Add a user to the Ubuntu sudo group
sudo usermod -aG sudo user1

# Check sudo privileges
sudo -l -U user1
```

---

## Important Security Takeaways

1. Keep private SSH keys confidential.
2. Use `visudo` to safely edit sudoers configuration.
3. Prefer the sudo group over unrestricted passwordless sudo.
4. Avoid enabling direct root SSH login unless there is a specific need.
5. Use SSH keys and least-privilege permissions for remote server access.

---

**Dated:** 28 November 2026