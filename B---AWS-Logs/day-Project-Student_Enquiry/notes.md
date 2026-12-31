# AWS Student Enquiry / EasyCRUD Project Setup

> **Goal:** Deploy a student enquiry CRUD application so students can submit enquiries and the application can store and retrieve them from a managed MariaDB database.
>
> **Reference repository:** https://github.com/Rohit-1920/EasyCRUD-Updated

---

## 1. Problem Statement

Students are currently unable to make enquiries through the application. The project will provide a web interface where students can submit and manage enquiry/student details. The frontend sends requests to a backend API, and the backend stores the data in an AWS managed relational database.

## 2. High-level Architecture

```text
Student's browser
       |
       | HTTP/HTTPS (80/443)
       v
Frontend on EC2 (or container)
       |
       | API requests (backend port 8080)
       v
Backend on EC2 (or container)
       |
       | MariaDB TCP connection (3306)
       v
Amazon RDS for MariaDB (private)
       |
       v
student_db database -> students table
```

**Important:** The selected database engine, MariaDB 11.8.9, is an **Amazon RDS for MariaDB** database. It is not Amazon Aurora. Aurora is a separate RDS database engine option (Aurora MySQL-Compatible or Aurora PostgreSQL-Compatible). Use the RDS MariaDB option for the configuration in these notes.

## 3. Project Components

1. **Database:** Amazon RDS for MariaDB.
2. **Backend:** Application API cloned from the GitHub repository.
3. **Frontend:** Web interface from the same repository.
4. **Compute:** EC2 instance to host the backend and frontend (or Docker containers, if following the repository's Compose setup).

---

# Part A — Database Setup (Amazon RDS for MariaDB)

## 4. Create the RDS Database

1. Sign in to the AWS Management Console.
2. Open **RDS** → **Databases** → **Create database**.
3. Select **Standard create** / **Full configuration** (console wording can vary).
4. Select the database engine **MariaDB**.
5. Select engine version **MariaDB 11.8.9**, if it is available in the selected AWS Region. If it is not listed, select an available supported version and record the version used.
6. Choose the required template/instance configuration. For a learning lab, use a low-cost eligible configuration and check the current estimate before creating it.
7. Set the DB instance identifier, for example:
   - `student-db`
8. Set master credentials:
   - Master username: `admin`
   - Master password: create a strong unique password and store it securely.
9. **Instance configuration:** use the selected/default configuration appropriate for the lab.
10. **Storage:**
    - Storage type in the original lab notes: `gp2`
    - Allocated storage: `20 GiB`
    - Note: for a new deployment, compare `gp3` availability and pricing; gp2 is retained here to match the lab configuration.
11. **Connectivity:**
    - Do not enable public access.
    - Keep the database in a VPC reachable by the EC2 application server.
    - If using the console's EC2 connection wizard, you can leave automatic EC2 connection disabled and configure security groups manually in the next section.
12. **VPC security group:** select the wizard-created security group only if you understand its rules; otherwise create a dedicated DB security group as described below.
13. Keep other settings at suitable defaults for the lab, review the estimated cost, and choose **Create database**.
14. Wait until the DB status becomes **Available**.

## 5. Configure Security Groups

The database must be private. Do not open MariaDB port 3306 to the entire internet.

### Recommended security-group design

| Security group | Attached to | Inbound rule |
|---|---|---|
| `student-app-sg` | EC2 application instance | TCP 22 from your trusted public IP; TCP 80 (and 443 if HTTPS is configured) from intended users |
| `student-db-sg` | RDS MariaDB instance | TCP 3306 with source set to `student-app-sg` (the EC2 security group) |

Steps:

1. Open **EC2 → Security Groups**.
2. Select the security group attached to the RDS instance (or create `student-db-sg`).
3. Edit **Inbound rules**.
4. Add:
   - Type: MySQL/Aurora
   - Protocol: TCP
   - Port: `3306`
   - Source: the **EC2 application's security group ID**, not `0.0.0.0/0`.
5. Confirm the EC2 instance and RDS instance are in the same VPC, or that appropriate routing exists between their VPCs.
6. Keep RDS **Public access = No**.

> Security groups are stateful. A DB inbound rule allowing TCP 3306 from the EC2 security group is normally sufficient for the return traffic.

## 6. Collect RDS Connection Details

Open **RDS → Databases → student-db → Connectivity & security** and copy the endpoint.

| Setting | Value |
|---|---|
| DB host | `<RDS endpoint>` |
| DB port | `3306` |
| DB master username | `admin` |
| DB password | The password created during RDS setup (do not write it in source code or commit it) |
| Database name | `student_db` |

The endpoint is a DNS hostname, not an IP address. Use the endpoint in the application configuration.

---

# Part B — EC2 Setup and Database Connectivity

## 7. Launch an EC2 Instance

1. Open **EC2 → Instances → Launch instances**.
2. Name: `student-app-server`.
3. Choose an Ubuntu Server AMI supported by the project dependencies.
4. Select an instance type suitable for the lab and check its cost.
5. Select the same VPC as RDS and a subnet with the required network access.
6. Attach `student-app-sg`.
7. Configure a key pair and launch the instance.
8. Connect using EC2 Instance Connect or SSH:

```bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

## 8. Update Ubuntu and Install Basic Tools

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git curl unzip
```

Install the MariaDB/MySQL-compatible command-line client:

```bash
sudo apt install -y mariadb-client
```

If the package is unavailable for the chosen Ubuntu release, check the distribution's package name for its MySQL-compatible client.

## 9. Test the EC2-to-RDS Connection

Use the endpoint copied from the RDS console:

```bash
mariadb -h <RDS-ENDPOINT> -P 3306 -u admin -p
```

You can also use the MySQL-compatible command if installed:

```bash
mysql -h <RDS-ENDPOINT> -P 3306 -u admin -p
```

Enter the password when prompted. Do not put the password directly in the command because it can be exposed in shell history or process information.

After login, check the server:

```sql
SELECT VERSION();
SHOW DATABASES;
```

### Create the application database

```sql
CREATE DATABASE student_db
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

### Create a dedicated application user (recommended)

Do not use the RDS master account in the deployed application. Create a separate account with permissions only on the project database. Replace the password with a strong unique value.

```sql
CREATE USER 'student_app'@'%' IDENTIFIED BY '<STRONG_APP_PASSWORD>';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX
ON student_db.* TO 'student_app'@'%';
FLUSH PRIVILEGES;
```

The `%` host wildcard is constrained by the RDS security group and network access. If your environment supports a narrower host restriction, use it. Do not grant global privileges or remote root access to the application.

### Create the students table

The reference repository README documents a `students` table with these fields. Create it if the backend does not create it automatically:

```sql
USE student_db;

CREATE TABLE IF NOT EXISTS students (
  id BIGINT NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) DEFAULT NULL,
  email VARCHAR(255) DEFAULT NULL,
  course VARCHAR(255) DEFAULT NULL,
  student_class VARCHAR(255) DEFAULT NULL,
  percentage DOUBLE DEFAULT NULL,
  branch VARCHAR(255) DEFAULT NULL,
  mobile_number VARCHAR(255) DEFAULT NULL,
  PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Verify:

```sql
SHOW TABLES;
DESCRIBE students;
EXIT;
```

> The repository README shows the `students` table structure. Confirm the backend's actual entity/model and schema configuration before applying this manually; the application may create or update tables itself.

---

# Part C — Backend Setup

## 10. Clone the GitHub Repository

Repository: https://github.com/Rohit-1920/EasyCRUD-Updated

```bash
cd ~
git clone https://github.com/Rohit-1920/EasyCRUD-Updated.git
cd EasyCRUD-Updated
ls -la
```

The repository root contains `backend/`, `frontend/`, `README.md`, `compose.yml`, and `test/`.

Before installing dependencies, inspect the backend files to identify the actual framework and build tool:

```bash
cd ~/EasyCRUD-Updated/backend
ls -la
find . -maxdepth 2 -type f | sort | head -200
```

Look for files such as `pom.xml` (Maven/Spring Boot), `build.gradle` (Gradle), `package.json` (Node.js), or the repository's backend Dockerfile. Follow the commands and configuration in the actual backend directory. Do not assume a framework based only on the folder name.

## 11. Configure Backend Database Credentials

The repository README identifies these database configuration values:

- `DB_HOST`
- `DB_USER`
- `DB_PASS`
- `DB_PORT`
- `DB_NAME`

Use the RDS endpoint and the dedicated application database user:

```env
DB_HOST=<RDS-ENDPOINT>
DB_USER=student_app
DB_PASS=<STRONG_APP_PASSWORD>
DB_PORT=3306
DB_NAME=student_db
```

Create the environment file in the location expected by the backend. For example, if the backend uses a `.env` file:

```bash
nano .env
```

Paste the values, save, and exit. Ensure the backend actually loads these variable names. Some frameworks use different names or a JDBC URL; adapt the configuration to the repository's code.

Protect secrets:

```bash
chmod 600 .env
```

Add `.env` to `.gitignore` and never commit credentials:

```gitignore
.env
.env.*
!.env.example
```

Create an `.env.example` containing placeholder values only, if the project needs a configuration template.

## 12. Install Dependencies, Build and Run the Backend

Use the build tool discovered in `backend/` and follow its README/Dockerfile instructions. Examples only:

**If the backend is a Node.js project:**

```bash
cd ~/EasyCRUD-Updated/backend
npm install
```

Then use the scripts listed by:

```bash
npm run
```

Start it using the actual script, commonly `npm start` or `npm run start`.

**If the backend is a Maven/Spring Boot project:**

```bash
cd ~/EasyCRUD-Updated/backend
./mvnw clean package
```

If the wrapper is not present, install Maven and use `mvn clean package`. Run the generated JAR using the exact filename under `target/`:

```bash
java -jar target/<generated-jar-name>.jar
```

Do not run both examples; use only the commands matching the actual backend project.

## 13. Verify Backend

Check the backend process/logs and confirm it listens on the port configured by the project. The repository's Compose file maps backend port `8080` to host port `8080`.

From the EC2 instance, test the appropriate health/API endpoint if one is defined:

```bash
curl -i http://localhost:8080/
```

A `404` at `/` does not necessarily mean the API is down; test a real endpoint documented by the application. Check logs for database authentication, DNS, or connection errors.

---

# Part D — Frontend Setup

## 14. Install Frontend Dependencies

Open another terminal or stop/start from the project root:

```bash
cd ~/EasyCRUD-Updated/frontend
ls -la
```

Inspect `package.json` and follow its scripts. For a Node-based frontend:

```bash
npm install
npm run
```

Run the available development/build script. Common examples are `npm run build` and `npm start`, but use the actual scripts defined in this repository.

## 15. Configure the Frontend API URL

The frontend must send API requests to the backend's reachable address. Search the frontend source for existing API URLs:

```bash
cd ~/EasyCRUD-Updated/frontend
grep -RniE 'localhost:8080|axios|fetch\(' src . 2>/dev/null | head -100
```

Replace development-only URLs such as `http://localhost:8080` with a configurable API base URL pointing to the deployed backend. Use the environment-variable convention supported by the frontend build tool (for example, Create React App uses `REACT_APP_...`; Vite uses `VITE_...`). Do not assume one convention without checking `package.json` and the source.

Example value (replace with the real backend DNS/IP and port):

```text
http://<EC2-PUBLIC-DNS-OR-DOMAIN>:8080
```

For production, prefer HTTPS and a domain/reverse proxy rather than exposing the backend directly to all users.

Build the frontend using the script in `package.json`, commonly:

```bash
npm run build
```

---

# Part E — Run with Docker Compose (Repository Option)

## 16. Understand the Included Compose File

The repository includes a root-level `compose.yml`. Its published configuration defines:

- Backend build context: `./backend`
- Backend Dockerfile: `dockerfile`
- Backend port mapping: `8080:8080`
- Frontend build context: `./frontend`
- Frontend Dockerfile: `dockerfile`
- Frontend port mapping: `80:80`
- Frontend depends on the backend service

The Compose file shown in the repository comments out a database service. This means the intended database can be the external RDS instance rather than a database container.

Inspect both Dockerfiles and the Compose file on the EC2 instance before running. Ensure the backend container receives the DB environment variables and can resolve/reach the RDS endpoint.

## 17. Install Docker and Compose Plugin on Ubuntu

Use Docker's official installation instructions for the Ubuntu release. After installation, verify:

```bash
docker --version
docker compose version
```

## 18. Configure and Start the Application

From the repository root, provide the backend's required environment variables through a protected environment file or Compose configuration. Confirm the backend service is configured to read them.

```bash
cd ~/EasyCRUD-Updated
docker compose config
docker compose build
docker compose up -d
```

Check running containers and logs:

```bash
docker compose ps
docker compose logs --tail=100 backend
docker compose logs --tail=100 frontend
```

If the backend Dockerfile or frontend Dockerfile is missing, or Compose reports a build error, follow the repository's actual deployment instructions and correct the Dockerfile path/configuration rather than guessing.

---

# Part F — End-to-End Testing

## 19. Verify the Application Flow

1. Open the EC2 public DNS/domain in a browser over HTTP (port 80), or HTTPS if configured.
2. Confirm the frontend page loads.
3. Submit a sample student enquiry using valid test data.
4. Confirm the frontend receives a successful response from the backend.
5. Connect to RDS from EC2 and verify the record:

```bash
mariadb -h <RDS-ENDPOINT> -P 3306 -u student_app -p student_db
```

```sql
SELECT * FROM students ORDER BY id DESC LIMIT 10;
```

6. Test viewing/listing, updating, and deleting records if those CRUD operations are included in the application.
7. Check browser developer tools → Network for failed API calls or CORS errors.
8. Check backend logs if a request fails.

## 20. Network Ports Summary

| Port | Protocol | Purpose | Recommended source |
|---|---|---|---|
| 22 | TCP | SSH administration | Your trusted public IP only |
| 80 | TCP | HTTP frontend | Intended users / internet if public website |
| 443 | TCP | HTTPS frontend | Intended users / internet if public website |
| 8080 | TCP | Backend API | Prefer frontend/reverse-proxy security group only; avoid public exposure when possible |
| 3306 | TCP | RDS MariaDB | EC2 application security group only |

---

# Part G — Troubleshooting

## 21. Cannot Connect to RDS

Check all of the following:

- RDS status is `Available`.
- RDS endpoint hostname and port are correct.
- RDS is in the expected VPC.
- EC2 can reach the RDS subnet through VPC routing.
- RDS security group allows inbound TCP 3306 from the EC2 security group.
- The DB username/password are correct.
- RDS is private; do not try to connect from a laptop directly when Public access is disabled. Connect from the EC2 instance or use a secure VPN/bastion path.

Useful DNS check:

```bash
getent hosts <RDS-ENDPOINT>
```

Useful TCP check (install `netcat-openbsd` if needed):

```bash
sudo apt install -y netcat-openbsd
nc -vz <RDS-ENDPOINT> 3306
```

## 22. Access Denied / Authentication Error

- Confirm the username and password.
- Confirm the application is using the correct database user (`student_app`), not an unrelated local MySQL account.
- Confirm the user has privileges on `student_db`.
- Do not solve this by granting remote root access or global privileges.

## 23. Frontend Cannot Reach Backend

- Confirm the backend process/container is running.
- Confirm the backend listens on the expected interface and port.
- Check EC2 security group rules and the frontend API base URL.
- Check browser Network tab and backend logs.
- Configure CORS on the backend to allow the actual frontend origin if frontend and backend use different origins.
- Do not use `localhost` in a deployed browser API URL: in the browser, `localhost` refers to the user's own computer, not the EC2 instance.

## 24. Docker Compose Issues

```bash
docker compose config
docker compose ps
docker compose logs --tail=200
```

Check that the Dockerfiles exist at the exact paths referenced by `compose.yml`, that ports are not already occupied, and that the backend receives the RDS connection variables.

---

# Part H — Security and Cost Checklist

## 25. Security Checklist

- [ ] RDS Public access is **No**.
- [ ] RDS port 3306 is allowed only from the EC2 application security group.
- [ ] SSH port 22 is restricted to a trusted administrator IP.
- [ ] The application uses a dedicated DB user, not the RDS master user.
- [ ] Passwords and secrets are not committed to GitHub.
- [ ] `.env` permissions are restricted and `.env` is in `.gitignore`.
- [ ] HTTPS is configured before collecting real student information.
- [ ] Database backups/automated backups are configured and restore procedure is tested.
- [ ] Logs do not expose passwords, tokens, or sensitive student data.
- [ ] Test data is used during the lab; collect and retain real student data only with appropriate authorization and safeguards.

## 26. Cost Checklist

- Review RDS instance, storage, backup retention, and data-transfer charges.
- Review EC2 instance and EBS storage charges.
- Stop or delete lab resources when they are no longer required. Stopping an EC2 instance does not automatically stop RDS charges.
- Take a snapshot/backup before deleting a database if its data must be retained.
- Check the AWS Pricing Calculator and the RDS/EC2 billing pages for the selected Region and configuration.

---

# Quick Reference — Database Configuration

| Variable | Example / value |
|---|---|
| `DB_HOST` | `<RDS-ENDPOINT>` |
| `DB_USER` | `student_app` (recommended application user) |
| `DB_PASS` | `<STRONG_APP_PASSWORD>` |
| `DB_PORT` | `3306` |
| `DB_NAME` | `student_db` |

Master account for initial administration: `admin`. Keep its password in a secure password manager or approved secret store; do not place it in this notes file, Git repository, frontend code, or screenshots.

## Reference Links

- [EasyCRUD-Updated GitHub repository](https://github.com/Rohit-1920/EasyCRUD-Updated)
- [Repository README — MariaDB and students table setup](https://github.com/Rohit-1920/EasyCRUD-Updated/blob/main/README.md)
- [Repository Docker Compose configuration](https://github.com/Rohit-1920/EasyCRUD-Updated/blob/main/compose.yml)
- [Amazon RDS for MariaDB documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_MariaDB.html)
- [Amazon RDS security groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.RDSSecurityGroups.html)
- [Amazon EC2 documentation](https://docs.aws.amazon.com/ec2/)

---
**Dated:** 21 December 2026
