# AWS RDS, DynamoDB, Read Replicas, RDS Proxy & MySQL Database Backup

## 1. AWS Database Services

AWS provides two major database services:

| Service | Database Type | Description |
|---|---|---|
| DynamoDB | NoSQL | Fully managed, serverless NoSQL database service. |
| RDS | Relational SQL | Managed relational database service supporting MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, etc. |

### Amazon RDS (Relational Database Service)

- RDS is a managed database service provided by AWS.
- AWS manages much of the database infrastructure, maintenance, backups, patching and monitoring.
- Supports automatic backups and database monitoring.
- Provides options for scaling storage and compute resources.
- Supports read replicas for read-heavy workloads.
- Supports Multi-AZ deployments for high availability.

**Important:** AWS manages much of the database administration, but users still need to configure scaling, availability, security and other settings according to their requirements.

---

## 2. Read Replica

### What is a Read Replica?

A Read Replica is a copy of the primary database used to handle read-only queries.

- The primary database handles both **READ** and **WRITE** operations.
- Read replicas primarily handle **READ** operations.
- Replicas reduce the read workload on the primary database.
- Multiple read replicas can be created depending on workload requirements.
- Data is generally replicated asynchronously from the primary database to replicas.

![Amazon RDS Read Replica Architecture](images\rds-read-replica-architecture.png)

### Example

Suppose an application has 10,000 users:

- 2,000 users are inserting or updating records.
- 8,000 users are fetching or viewing records.

Instead of sending all requests to the primary database:

1. The primary database handles `INSERT`, `UPDATE` and `DELETE` operations.
2. Read replicas handle `SELECT` operations.
3. This reduces the read workload on the primary database.
4. Application performance can improve.

### What happens when the primary database goes down?

**Important:** A Read Replica does not automatically become the primary database simply because the primary fails.

- A read replica can be manually promoted to become a standalone database.
- If automatic failover is required, configure an RDS Multi-AZ deployment.
- After promotion, a new replica can be created if required.

### Read Replica vs Multi-AZ

| Feature | Read Replica | Multi-AZ |
|---|---|---|
| Main purpose | Read scalability | High availability |
| Read queries | Yes | Standby is not normally used for read traffic in a standard Multi-AZ DB instance deployment |
| Write queries | No, while it remains a replica | Primary handles writes |
| Replication | Generally asynchronous | Synchronous for standard Multi-AZ DB instance deployments |
| Automatic failover | No automatic failover just because it is a read replica | Yes |
| Main benefit | Distributes read workload | Improves availability |

---

## 3. RDS Proxy

### What is RDS Proxy?

Amazon RDS Proxy is a fully managed database proxy that sits between an application and an RDS database.

![Amazon RDS Proxy Architecture](images\rds-proxy-architecture.png)

### Why do we use RDS Proxy?

Suppose thousands of users send requests to an application simultaneously.

**Without a proxy:**
- A large number of database connections may be created.
- Database connection limits may be reached.
- The database may experience high resource utilization.
- Applications may experience connection failures.

**With RDS Proxy:**
- Manages and reuses database connections (connection pooling).
- Helps applications handle traffic spikes.
- Reduces connection overhead on the database.
- Improves application resilience during database failovers.
- Supports database authentication and access management through IAM and AWS Secrets Manager.

**Note:** RDS Proxy helps protect database availability from connection overload. It is not a firewall or a complete solution for protecting against cyberattacks.

---

## 4. MySQL

### What is MySQL?

MySQL is a relational database management system (RDBMS) that uses SQL (Structured Query Language) to store, manage and retrieve data.

**Default MySQL port:** `3306`

### Steps to Install MySQL on Ubuntu

**Step 1: Update package lists**

```bash
sudo apt update
```

**Step 2: Install MySQL Server**

```bash
sudo apt install mysql-server -y
```

**Step 3: Secure MySQL installation**

```bash
sudo mysql_secure_installation
```

This helps configure security settings such as removing anonymous users, disabling remote root login and removing the test database.

**Step 4: Check MySQL service**

```bash
sudo systemctl status mysql
```

**Step 5: Login to MySQL**

Login locally using the Ubuntu socket-authenticated root account:

```bash
sudo mysql
```

Login using a username and password:

```bash
mysql -h localhost -u root -p
```

Login using an IP address:

```bash
mysql -h <IP_ADDRESS> -u <USERNAME> -p
```

**Note:** Remote login requires MySQL to listen on the appropriate interface, a permitted MySQL user/host combination, and suitable security group and firewall rules.

---

## 5. Practical: Creating Database Tables in MySQL

### Create CDEC Table

```sql
CREATE TABLE CDEC (
    Batch_no VARCHAR(10),
    StartDate VARCHAR(20),
    ExpEndDate VARCHAR(20),
    Tutor_name VARCHAR(30),
    Centre_Location VARCHAR(30)
);
```

### Insert Records

```sql
INSERT INTO CDEC VALUES
("B82", "12 October 2026", "12 April 2027", "Rohit Sir", "Kothrud");

INSERT INTO CDEC VALUES
("B83", "2 November 2026", "12 May 2027", "Prathmesh Sir", "Kothrud");

INSERT INTO CDEC VALUES
("B84", "2 November 2026", "12 May 2027", "Atul Sir", "Nagpur");

INSERT INTO CDEC VALUES
("B85", "13 October 2026", "20 May 2027", "Rohit Sir", "Kothrud");
```

### Create B82 Table

```sql
CREATE TABLE B82 (
    StudentName VARCHAR(100),
    DOB DATE,
    Email VARCHAR(120),
    Aadhar_Number CHAR(12),
    Phone_no VARCHAR(10),
    Full_address VARCHAR(255)
);
```

### Insert Student Record

```sql
INSERT INTO B82
(StudentName, DOB, Email, Aadhar_Number, Phone_no, Full_address)
VALUES
(
    'Shivam Thokal',
    '2003-10-07',
    'mail.shivam.thokal@gmail.com',
    '331100112222',
    '1234567891',
    'Mayur Colony, Kothrud, Pune'
);
```

### View Records

```sql
SELECT * FROM CDEC;
SELECT * FROM B82;
```

---

## 6. MySQL Database Backup

### What is Database Backup?

Database backup is the process of creating a copy of a database so that the data can be restored if the original database is accidentally deleted, corrupted or lost.

MySQL provides a command-line utility called `mysqldump` to create logical database backups.

### A. Create Database Backup

**Syntax:**

```bash
mysqldump -u <USERNAME> -p <DATABASE_NAME> > <BACKUP_FILE_PATH>
```

**Example:**

```bash
mysqldump -u root -p cloudblitz > /home/cloudblitz.sql
```

Explanation:

| Command | Description |
|---|---|
| `mysqldump` | MySQL backup utility |
| `-u root` | Database username |
| `-p` | Prompt for password |
| `cloudblitz` | Database name |
| `>` | Redirect output to a file |
| `/home/cloudblitz.sql` | Backup file location |

After executing the command, enter the MySQL password. The backup will be stored at `/home/cloudblitz.sql`.

### B. Verify Backup File

```bash
ls -lh /home/cloudblitz.sql
```

To view the beginning of the backup file:

```bash
head -n 20 /home/cloudblitz.sql
```

### C. Restore Database from Backup

**Step 1: Create the database if it does not exist.**

```bash
mysql -u root -p -e "CREATE DATABASE cloudblitz;"
```

**Step 2: Restore the backup.**

```bash
mysql -u root -p cloudblitz < /home/cloudblitz.sql
```

Explanation:

| Command | Description |
|---|---|
| `mysql` | MySQL client |
| `-u root` | Database username |
| `-p` | Prompt for password |
| `cloudblitz` | Target database |
| `<` | Redirect file contents as SQL input |
| `/home/cloudblitz.sql` | Backup file |

### D. Delete Database

To delete a database:

```sql
DROP DATABASE cloudblitz;
```

To verify:

```sql
SHOW DATABASES;
```

**Important:** `DROP DATABASE` permanently deletes the database and its tables. Always verify that a valid backup exists before executing it.

### E. Restore After Deleting the Database

If you have deleted the database but still have the backup file:

**Step 1: Create the database again.**

```sql
CREATE DATABASE cloudblitz;
```

**Step 2: Exit MySQL.**

```sql
EXIT;
```

**Step 3: Restore the database from the Ubuntu terminal.**

```bash
mysql -u root -p cloudblitz < /home/cloudblitz.sql
```

**Step 4: Verify restored data.**

```bash
mysql -u root -p
```

```sql
USE cloudblitz;
SHOW TABLES;
SELECT * FROM CDEC;
```

---

## 7. Download MySQL Backup from EC2 to Local Windows Machine

If the backup file is stored on an Ubuntu EC2 instance and you want to download it to your Windows machine, use `scp`.

Run this command in Windows PowerShell:

```powershell
scp -i "cloudblitz.pem" ubuntu@<EC2_PUBLIC_IP>:/home/cloudblitz.sql .
```

The backup file will be downloaded to your current PowerShell directory.

To upload a backup from Windows to EC2:

```powershell
scp -i "cloudblitz.pem" .\cloudblitz.sql ubuntu@<EC2_PUBLIC_IP>:/home/ubuntu/
```

**Note:** Replace the key filename, EC2 public IP and remote file path with your actual values. The SSH user may differ depending on the AMI.

---

## 8. Quick Revision

| Topic | Important Point |
|---|---|
| DynamoDB | NoSQL database |
| RDS | Managed relational database |
| Read Replica | Handles read queries |
| Primary DB | Handles read and write queries |
| Multi-AZ | High availability and automatic failover |
| RDS Proxy | Connection pooling and connection management |
| MySQL | Relational database |
| MySQL Port | `3306` |
| `mysqldump` | Creates database backup |
| `>` | Writes command output to a file |
| `<` | Reads file contents as command input |
| `DROP DATABASE` | Deletes a database |
| `CREATE DATABASE` | Creates a database |

---

## 9. Important MySQL Commands Cheat Sheet

| Task | Command |
|---|---|
| Login | `mysql -u root -p` |
| Show databases | `SHOW DATABASES;` |
| Create database | `CREATE DATABASE dbname;` |
| Delete database | `DROP DATABASE dbname;` |
| Select database | `USE dbname;` |
| Show tables | `SHOW TABLES;` |
| View records | `SELECT * FROM tablename;` |
| Create backup | `mysqldump -u root -p dbname > backup.sql` |
| Restore backup | `mysql -u root -p dbname < backup.sql` |
| Check MySQL service | `sudo systemctl status mysql` |
| Restart MySQL | `sudo systemctl restart mysql` |

---

## 10. Production Best Practices

For production databases, learn and configure:

- Automated RDS backups.
- Point-in-time recovery (PITR).
- Manual and automated snapshots.
- Cross-region backups where required.
- Backup retention policies.
- Periodic restore testing.
- Encryption at rest and in transit.
- Least-privilege database access.

A manual `mysqldump` is useful for learning and migration, but should not be your only production backup strategy.

---

**Dated:** 18 December 2026