# DevSecOps Segmented Security Lab

## 1. Project Overview

This project is a containerized and intentionally vulnerable security laboratory developed as part of the Code213 DevSecOps Vacation Project.

The objective is to build an isolated Docker environment where a player can connect to a minimal attacker container through SSH, access a vulnerable application through an Nginx reverse proxy, exploit an intentional SQL Injection vulnerability, and retrieve a hidden challenge flag.

The laboratory demonstrates:

- Docker containerization and orchestration.
- Network segmentation and isolation.
- SSH-based attacker access.
- SQL Injection exploitation.
- PostgreSQL database integration.
- Git and GitHub collaboration.
- Security remediation practices.

**Important:** This environment is intended exclusively for authorized educational testing inside the local Code213 laboratory.

## 2. Architecture

The laboratory contains four main services:

| Service | Technology | Network | Purpose |
|---|---|---|---|
| attacker | Alpine/Debian Slim | attack-net | SSH access and attack tools |
| proxy | Nginx 1.28 | attack-net + internal-net | Single entry point |
| web-app | Python 3.12 | internal-net | Vulnerable application |
| db | PostgreSQL 16 | internal-net | Database and challenge flag |

### Network Segmentation

Two Docker networks are used:

- `attack-net`: Connects the attacker container to the Nginx proxy.
- `internal-net`: A private network configured with `internal: true`, connecting the proxy, application and database.

Only the attacker SSH port is published to the host machine.

```text
HOST MACHINE
    |
    | SSH: 127.0.0.1:2222
    |
    v
+-----------------------+
|       ATTACKER        |
|       SSH / Tools     |
|       attack-net      |
+-----------------------+
    |
    | HTTP
    v
+-----------------------+
|       NGINX           |
|       Port 80         |
| attack-net            |
| internal-net          |
+-----------------------+
    |
    | HTTP
    v
+-----------------------+
|       WEB-APP         |
|    Python 3.12        |
|    Port 8000*         |
|    internal-net       |
+-----------------------+
    |
    | PostgreSQL
    v
+-----------------------+
|      DATABASE         |
|    PostgreSQL 16      |
|    Port 5432          |
|    internal-net       |
|    db-data volume     |
+-----------------------+
```

*The Python application handover specifies port 8000. The Compose and Nginx configurations must use the same target port.*

### Security Rules

- `internal-net` must use `internal: true`.
- The attacker container must only belong to `attack-net`.
- Nginx is the only target service connected to both networks.
- Backend services must not be directly accessible from the attacker.
- No vulnerable target ports are published to the host.
- Only the attacker's SSH port is exposed, bound to `127.0.0.1`.

## 3. Technology Stack

- Docker Engine
- Docker Compose V2
- Nginx 1.28
- Python 3.12-slim
- PostgreSQL 16
- OpenSSH
- Git and GitHub

## 4. Application Structure

```text
devsecops-security-lab/
│
├── compose.yaml
├── README.md
├── WALKTHROUGH.md
├── .gitignore
├── .env.example
├── lab_manifest_v2.yml
│
├── attacker/
│   └── Dockerfile
│
├── proxy/
│   └── nginx.conf
│
├── app/
│   ├── Dockerfile
│   └── server.py
│
└── db/
    └── init.sql
```

## 5. Database Structure

The PostgreSQL database contains two tables:

- `items`: Contains sample records such as `alpha` and `beta`.
- `flags`: Stores the challenge flag.

The initialization script is located at:

```text
db/init.sql
```

The current development flag is:

```text
CODE213{dummy_test_flag}
```

This is a dummy testing flag and must be replaced or confirmed by the team before final delivery.

Database persistence is provided through the named Docker volume:

```text
db-data
```

## 6. Environment Configuration

Before launching the project, create the local environment file:

```powershell
cp .env.example .env
```

Edit `.env` and configure the required passwords.

The application expects the following environment variables:

| Variable | Default |
|---|---|
| DB_HOST | db |
| DB_PORT | 5432 |
| DB_NAME | appdb |
| DB_USER | appuser |
| DB_PASS | Must be configured |

Never commit `.env` or real credentials to GitHub.

Only `.env.example` should be included in the repository.

## 7. Installation and Launch

### Requirements

Make sure Docker Desktop and Docker Compose V2 are installed and running.

Check the installation:

```powershell
docker --version
docker compose version
```

### Clone the repository

```powershell
git clone <GITHUB_REPOSITORY_URL>
cd devsecops-security-lab
```

### Configure environment variables

```powershell
cp .env.example .env
```

Edit `.env` and configure the database passwords.

### Build and start the laboratory

```powershell
docker compose up -d --build
```

### Check running containers

```powershell
docker compose ps
```

### Check service logs

```powershell
docker compose logs
```

## 8. SSH Access

Connect to the attacker container from the host machine:

```powershell
ssh -p 2222 player@127.0.0.1
```

The attacker container provides the environment used to perform the laboratory exercises.

The final SSH username and installed tools must be confirmed against the attacker image delivered by Role 3.

## 9. Network Isolation Verification

All attack operations must be performed from inside the attacker SSH session.

### Test the entry point

```bash
curl http://proxy/
```

The Nginx proxy should respond.

### Test backend isolation

The attacker must not be able to access backend services directly.

For example:

```bash
curl http://web-app:8000/healthz
```

Direct database access must also fail:

```bash
nc -zv db 5432
```

These checks demonstrate the intended network segmentation.

## 10. Vulnerability: SQL Injection

The laboratory contains an intentionally vulnerable search endpoint:

```text
GET /search?name=<query>
```

The vulnerability is located in the SQL query construction inside:

```text
app/server.py
```

The application uses unsafe string formatting or f-string concatenation to construct SQL queries using user input.

As a result, specially crafted input can alter the SQL query and potentially expose information stored in the database, including the hidden challenge flag.

The intended attack path is:

```text
Attacker
   |
   v
Nginx Proxy
   |
   v
Python Web Application
   |
   v
PostgreSQL Database
   |
   v
Challenge Flag
```

The complete reproducible exploitation procedure is documented in `WALKTHROUGH.md`.

## 11. How to Fix / Remediation

The SQL Injection vulnerability must be fixed by using parameterized SQL queries instead of concatenating user input into SQL statements.

### Vulnerable approach

```python
query = f"SELECT * FROM items WHERE name = '{name}'"
cursor.execute(query)
```

This approach is unsafe because user input becomes part of the SQL command.

### Secure approach

```python
query = "SELECT * FROM items WHERE name = %s"
cursor.execute(query, (name,))
```

With parameterized queries, PostgreSQL treats user input as data rather than executable SQL instructions.

### Additional Security Recommendations

- Validate and constrain user input.
- Apply the principle of least privilege to database accounts.
- Never expose PostgreSQL directly to the host.
- Store credentials in environment variables or a secure secrets manager.
- Avoid displaying sensitive database errors to users.
- Keep Python dependencies and Docker images updated.
- Maintain network segmentation between attacker and backend services.
- Add security tests to detect SQL Injection regressions.

## 12. Git and GitHub Collaboration

The team uses separate feature branches for each role.

| Role | Branch |
|---|---|
| Role 1 – Infrastructure | `feature/compose-infra` |
| Role 2 – Vulnerable Target | `feature/vulnerable-target` |
| Role 3 – Attacker Box | `feature/attacker-box` |
| Role 4 – Documentation and Git Lead | `feature/walkthrough-docs` |

All contributions must be integrated into `main` through reviewed Pull Requests.

Direct pushes to `main` are not permitted after repository initialization.

### Commit Message Convention

All commits must use the required prefix:

```text
lab[sec213]:
```

Example:

```bash
git commit -m "lab[sec213]: update project documentation"
```

## 13. Project Status

The following components are part of the current development handover:

- Docker network architecture.
- Nginx reverse proxy.
- Python application.
- PostgreSQL database.
- Database initialization script.
- SQL Injection entry point.
- Documentation and remediation guide.

The following items must be finalized before project submission:

- Final vulnerability testing and exploitation proof.
- Final attacker image and image-size verification.
- Complete walkthrough with reproducible commands.
- Verification of all healthchecks.
- Review and merge of all team Pull Requests.
- Final verification of port configuration and SSH username.

## 14. Ethical and Security Notice

This project is designed exclusively for educational purposes within the authorized Code213 private laboratory environment.

Never deploy intentionally vulnerable services to public infrastructure or attack systems without explicit authorization.

All credentials and flags used in this project must be synthetic.

---

**Code213 Academy – DevSecOps Vacation Project**

**Team Capstone – Segmented Security Lab**