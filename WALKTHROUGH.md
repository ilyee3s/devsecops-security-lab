# WALKTHROUGH – DevSecOps Segmented Security Lab

## 1. Introduction

This document describes the complete procedure for testing the Code213 segmented security laboratory.

The objective is to demonstrate:

- SSH access to the attacker container.
- Docker network segmentation.
- Access to the application through the Nginx proxy.
- The intentional SQL Injection vulnerability.
- Retrieval of the challenge flag from PostgreSQL.

All tests are performed exclusively inside the authorized local Docker laboratory.

## 2. Start the Laboratory

From the project root directory, configure the environment:

```powershell
cp .env.example .env
```

Edit the `.env` file and configure the required database passwords.

Build and start all containers:

```powershell
docker compose up -d --build
```

Check the running containers:

```powershell
docker compose ps
```

Check service logs:

```powershell
docker compose logs
```

Verify that the database, web application and proxy healthchecks report healthy status.

## 3. Connect to the Attacker Container

From the host machine, open PowerShell and connect using SSH:

```powershell
ssh -p 2222 player@127.0.0.1
```

The connection should open an interactive shell inside the attacker container.

The SSH username must be updated if the final Role 3 configuration uses the required `c213_operator` account instead of `player`.

All following network and exploitation commands are executed inside this SSH session.

## 4. Verify Network Segmentation

The attacker container belongs exclusively to `attack-net`.

The backend services are attached to the private `internal-net` network, configured with `internal: true`.

### 4.1 Test the Nginx Entry Point

From inside the attacker container:

```bash
curl -i http://proxy/
```

Expected result:

- The hostname `proxy` resolves through Docker DNS.
- The HTTP request reaches the Nginx container.
- Nginx responds to the request.

### 4.2 Test Direct Web Application Access

Try to access the backend directly:

```bash
curl --connect-timeout 3 http://web-app:8000/healthz
```

Expected result:

The connection should fail because the attacker container is not connected to `internal-net`.

### 4.3 Test Direct Database Access

Check PostgreSQL connectivity:

```bash
nc -zvw3 db 5432
```

Expected result:

The connection must fail because the database is isolated from `attack-net`.

These tests demonstrate that the attacker can reach the entry point but cannot directly communicate with backend services.

## 5. Verify the Application

The application exposes the following endpoints:

| Endpoint        | Description                                                            |
| --------------- | ---------------------------------------------------------------------- |
| `/healthz`      | Application healthcheck                                                |
| `/items`        | Retrieves database items                                               |
| `/search?name=` | Search endpoint containing the intentional SQL Injection vulnerability |

The application runs on Python 3.12-slim and communicates with PostgreSQL.

The Nginx proxy forwards requests to the Python application.

The internal application port is 8000 according to the Role 2 handover.

## 6. SQL Injection Demonstration

### 6.1 Identify the Vulnerable Endpoint

The vulnerable endpoint is:

```text
GET /search?name=<query>
```

The vulnerability is caused by unsafe SQL query construction using string formatting or f-string concatenation in `app/server.py`.

User-controlled input is inserted directly into the SQL statement.

### 6.2 Test the Search Functionality

From the attacker SSH shell:

```bash
curl -i "http://proxy/search?name=alpha"
```

The application should process the search request and return the matching item if the complete database integration is configured correctly.

### 6.3 Test the SQL Injection

The following test uses a controlled input designed to demonstrate SQL query manipulation:

```bash
curl -i --get \
  --data-urlencode "name=' OR '1'='1" \
  http://proxy/search
```

The exact response depends on the SQL query implemented in `app/server.py`.

### 6.4 Retrieve the Challenge Flag

The database initialization script is located at:

```text
db/init.sql
```

It initializes two tables:

- `items`
- `flags`

The challenge flag is stored in the `flags` table.

The final exploitation procedure must demonstrate that the vulnerable search endpoint allows the challenge flag to be retrieved through the proxy.

**Important:** The exact extraction request must be added after verifying the final SQL query, database column names and application response format.

Expected final output:

```text
CODE213{actual_team_flag}
```

The dummy development flag must not be presented as a successful final exploitation result unless it is the actual flag assigned to the team.

## 7. Exploitation Summary

The complete attack path is:

```text
Host Machine
     |
     | SSH
     v
Attacker Container
     |
     | HTTP through attack-net
     v
Nginx Proxy
     |
     | HTTP through internal-net
     v
Python Web Application
     |
     | PostgreSQL connection
     v
PostgreSQL Database
     |
     v
Challenge Flag
```

The attacker accesses the backend only through the designated entry point.

Direct connections to the application and database are blocked by Docker network segmentation.

## 8. Security Remediation

The vulnerability must be fixed by replacing unsafe SQL string formatting with parameterized queries.

### Vulnerable Code

```python
query = f"SELECT * FROM items WHERE name = '{name}'"
cursor.execute(query)
```

### Secure Code

```python
query = "SELECT * FROM items WHERE name = %s"
cursor.execute(query, (name,))
```

The parameterized query ensures that user input is treated as data rather than executable SQL.

After applying the fix:

1. Rebuild the web application image.
2. Restart the Docker services.
3. Repeat the search tests.
4. Verify that SQL Injection attempts no longer manipulate the SQL query.
5. Confirm that legitimate searches continue to work.

## 9. Final Verification Checklist

- [ ] Docker Compose starts successfully.
- [ ] Database healthcheck is healthy.
- [ ] Web application healthcheck is healthy.
- [ ] Nginx healthcheck is healthy.
- [ ] SSH connection to attacker works.
- [ ] Attacker can access `http://proxy/`.
- [ ] Direct access to `web-app` fails.
- [ ] Direct access to `db:5432` fails.
- [ ] SQL Injection is demonstrated against the intended endpoint.
- [ ] The real challenge flag is retrieved through the proxy.
- [ ] The remediation prevents SQL Injection.
- [ ] All commands are reproducible from the attacker SSH shell.

---

**Code213 Academy – DevSecOps Vacation Project**

**Role 4 – Exploit Author & Git Lead**
