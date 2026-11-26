# SonarQube Setup on AWS EC2 (Amazon Linux 2023)

This README explains how to install and configure **SonarQube Community Build** on an AWS EC2 instance using Docker and PostgreSQL.

## 1. Architecture

We will run two Docker containers on one EC2 instance:

- **SonarQube:** Performs static code analysis and reports bugs, vulnerabilities, and code smells.
- **PostgreSQL:** Stores SonarQube application data.

```text
                  Developer / Browser
                          |
                          | HTTP :9000
                          |
                    AWS EC2 Instance
                          |
                    Docker Network
                     /          \
                    /            \
             SonarQube         PostgreSQL
              :9000              :5432
```

## 2. Prerequisites

### AWS EC2 instance

Recommended starting configuration for this lab:

| Setting | Value |
|---|---|
| Operating System | Amazon Linux 2023 |
| Instance Type | t3.large |
| RAM | 8 GB |
| Storage | 30–40 GB gp3 |
| Architecture | 64-bit x86 |
| Application Port | 9000 |

> These are lab recommendations. SonarSource lists 4 GB RAM and 30 GB disk as starting requirements for a small-scale installation. Monitor resource usage as your projects grow.

### Security Group

Configure the EC2 security group with:

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | My IP |
| Custom TCP | 9000 | My IP |
| Custom TCP | 9000 | Jenkins Security Group (when integrating Jenkins) |

Do not expose PostgreSQL port 5432 publicly. It is only required for internal Docker communication.

## 3. Connect to EC2

From your local terminal:

```bash
ssh -i your-key.pem ec2-user@YOUR_EC2_PUBLIC_IP
```

Update the server:

```bash
sudo dnf update -y
```

## 4. Install Docker

Install Docker:

```bash
sudo dnf install docker -y
```

Start Docker:

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Verify installation:

```bash
sudo docker --version
sudo systemctl status docker
```

Run a test container:

```bash
sudo docker run hello-world
```

Expected result: Docker prints a message confirming that your installation is working.

## 5. Configure Linux Kernel Parameters

SonarQube uses Elasticsearch internally. Configure the required Linux kernel parameters:

```bash
sudo sysctl -w vm.max_map_count=524288
sudo sysctl -w fs.file-max=131072
```

Make the settings persistent after reboot:

```bash
sudo tee /etc/sysctl.d/99-sonarqube.conf <<'EOF'
vm.max_map_count=524288
fs.file-max=131072
EOF
```

Apply the configuration:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl vm.max_map_count
sysctl fs.file-max
```

Expected values:

```text
vm.max_map_count = 524288
fs.file-max = 131072
```

## 6. Create a Docker Network

Create a dedicated network so SonarQube can communicate with PostgreSQL using its container name.

```bash
sudo docker network create sonar-network
```

Verify:

```bash
sudo docker network ls
```

## 7. Create PostgreSQL Persistent Volume

Create a Docker volume to persist database data:

```bash
sudo docker volume create sonar-postgres-data
```

This ensures database files remain available when the PostgreSQL container is restarted or recreated.

## 8. Start PostgreSQL Container

Run PostgreSQL:

```bash
sudo docker run -d \
  --name sonar-postgres \
  --network sonar-network \
  --restart unless-stopped \
  -e POSTGRES_USER=sonar \
  -e POSTGRES_PASSWORD=YOUR_STRONG_DB_PASSWORD \
  -e POSTGRES_DB=sonar \
  -v sonar-postgres-data:/var/lib/postgresql/data \
  postgres:16
```

**Important:** Replace `YOUR_STRONG_DB_PASSWORD` with a strong password. Keep it private.

Check the container:

```bash
sudo docker ps
```

Check PostgreSQL readiness:

```bash
sudo docker exec sonar-postgres pg_isready -U sonar -d sonar
```

Expected output:

```text
/var/run/postgresql:5432 - accepting connections
```

## 9. Create SonarQube Persistent Volumes

Create volumes for SonarQube data, plugins, and logs:

```bash
sudo docker volume create sonarqube-data
sudo docker volume create sonarqube-extensions
sudo docker volume create sonarqube-logs
```

These volumes help preserve SonarQube data across container restarts and upgrades.

## 10. Start SonarQube Container

Pull the Community Build image:

```bash
sudo docker pull sonarqube:community
```

Start the container:

```bash
sudo docker run -d \
  --name sonarqube \
  --network sonar-network \
  --restart unless-stopped \
  -p 9000:9000 \
  --ulimit nofile=131072:131072 \
  --ulimit nproc=8192:8192 \
  -e SONAR_JDBC_URL=jdbc:postgresql://sonar-postgres:5432/sonar \
  -e SONAR_JDBC_USERNAME=sonar \
  -e SONAR_JDBC_PASSWORD=YOUR_STRONG_DB_PASSWORD \
  -v sonarqube-data:/opt/sonarqube/data \
  -v sonarqube-extensions:/opt/sonarqube/extensions \
  -v sonarqube-logs:/opt/sonarqube/logs \
  sonarqube:community
```

**Important:** Use the same PostgreSQL password you used in Step 8.

## 11. Verify SonarQube Installation

Check running containers:

```bash
sudo docker ps
```

You should see:

- `sonarqube`
- `sonar-postgres`

Check SonarQube logs:

```bash
sudo docker logs -f sonarqube
```

Wait until the logs indicate that SonarQube is operational.

Press `Ctrl + C` to exit log monitoring. This does not stop the container.

Check PostgreSQL again:

```bash
sudo docker exec sonar-postgres pg_isready -U sonar -d sonar
```

## 12. Access SonarQube Dashboard

Open this URL in your browser:

```text
http://YOUR_EC2_PUBLIC_IP:9000
```

Default login:

| Field | Value |
|---|---|
| Username | admin |
| Password | admin |

On the first login:

1. Sign in using the default credentials.
2. Change the default password.
3. Open the SonarQube dashboard.
4. Create a new project.

## 13. Create a SonarQube Project

1. Click **Create Project**.
2. Select **Locally** or the available manual project setup option.
3. Enter the project name:

```text
student-java-app
```

4. Set the project key:

```text
student-java-app
```

5. Generate a project analysis token.
6. Store the token securely.

**Do not commit the token to GitHub or share it publicly.** We will configure it as a Jenkins credential during CI/CD integration.

## 14. Useful Docker Commands

| Task | Command |
|---|---|
| List running containers | `sudo docker ps` |
| List all containers | `sudo docker ps -a` |
| View SonarQube logs | `sudo docker logs sonarqube` |
| Follow SonarQube logs | `sudo docker logs -f sonarqube` |
| View PostgreSQL logs | `sudo docker logs sonar-postgres` |
| Stop SonarQube | `sudo docker stop sonarqube` |
| Start SonarQube | `sudo docker start sonarqube` |
| Restart SonarQube | `sudo docker restart sonarqube` |
| Stop PostgreSQL | `sudo docker stop sonar-postgres` |
| Start PostgreSQL | `sudo docker start sonar-postgres` |
| Inspect Docker volumes | `sudo docker volume ls` |
| Inspect Docker network | `sudo docker network inspect sonar-network` |

## 15. Troubleshooting

### Issue 1: SonarQube dashboard is not opening

Check:

```bash
sudo docker ps
sudo docker logs --tail 100 sonarqube
sudo ss -lntp | grep 9000
```

Also verify that the EC2 security group allows inbound TCP port 9000 from your IP.

### Issue 2: SonarQube container keeps restarting

Check its logs:

```bash
sudo docker logs sonarqube
```

Check memory:

```bash
free -h
```

Check disk space:

```bash
df -h
```

Check kernel parameters:

```bash
sysctl vm.max_map_count
sysctl fs.file-max
```

### Issue 3: PostgreSQL connection failure

Check PostgreSQL:

```bash
sudo docker ps -a
sudo docker logs sonar-postgres
sudo docker exec sonar-postgres pg_isready -U sonar -d sonar
```

Verify that both containers are connected to the same Docker network:

```bash
sudo docker network inspect sonar-network
```

Verify that the database password configured in both containers is identical.

### Issue 4: SonarQube is slow to start

The first startup can take several minutes. Monitor the logs:

```bash
sudo docker logs -f sonarqube
```

Check available memory and disk space before changing the configuration.

## 16. CI/CD Integration with Jenkins

After SonarQube is running, connect it to Jenkins.

The intended architecture:

```text
             Developer
                 |
                 v
               GitHub
                 |
                 v
               Jenkins
                 |
                 | Code Analysis
                 v
              SonarQube
                 |
                 | Quality Gate
                 v
             Build Result
```

### Jenkins integration details

Use the following values when configuring Jenkins:

| Configuration | Value |
|---|---|
| SonarQube Name | SonarQube-Server |
| SonarQube URL | `http://SONAR_PRIVATE_IP:9000` |
| Authentication | SonarQube Token |
| Credential Type | Secret Text |

Use the SonarQube EC2 **private IP** for Jenkins-to-SonarQube communication when both instances are in the same VPC.

Add the SonarQube token to Jenkins Credentials. Do not hardcode it in a Jenkinsfile.

## 17. Final Verification Checklist

- [ ] EC2 instance is running.
- [ ] Docker is installed and running.
- [ ] Linux kernel parameters are configured.
- [ ] Docker network is created.
- [ ] PostgreSQL container is running.
- [ ] PostgreSQL reports accepting connections.
- [ ] SonarQube container is running.
- [ ] SonarQube logs indicate operational status.
- [ ] SonarQube dashboard opens on port 9000.
- [ ] Default admin password has been changed.
- [ ] A project has been created.
- [ ] An analysis token has been generated and stored securely.

## Official Documentation

- [SonarQube Community Build – Docker Installation](https://docs.sonarsource.com/sonarqube-community-build/server-installation/from-docker-image/installation-overview)
- [Set Up and Start the Container](https://docs.sonarsource.com/sonarqube-community-build/server-installation/from-docker-image/set-up-and-start-container)
- [SonarQube Server Host Requirements](https://docs.sonarsource.com/sonarqube-community-build/server-installation/server-host-requirements)

---

**Setup complete:** SonarQube Community Build is running on AWS EC2 using Docker, with PostgreSQL as its external database. The next step is to connect SonarQube with Jenkins and configure code analysis in the CI/CD pipeline.