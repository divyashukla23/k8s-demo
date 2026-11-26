# Nexus Repository 3 – Installation Guide

**Platform:** AWS EC2  
**Operating System:** Amazon Linux 2023  
**Installation Method:** Docker  
**Application Port:** 8081

## 1. Introduction

Nexus Repository is an artifact repository manager used to store, manage, and distribute software packages.

For a Java Maven project, Nexus can store:
- JAR files
- WAR files
- Maven dependencies
- Release artifacts
- Snapshot artifacts

## 2. Launch an EC2 Instance

Create an EC2 instance with the following configuration:

| Configuration | Value |
|---|---|
| Name | nexus-server |
| AMI | Amazon Linux 2023 |
| Instance Type | t3.medium |
| Storage | 40 GB gp3 |
| Architecture | 64-bit x86 |

### Security Group

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | My IP |
| Custom TCP | 8081 | My IP |

Keep the Nexus dashboard restricted to trusted IPs.

## 3. Connect to EC2

```bash
ssh -i your-key.pem ec2-user@YOUR_PUBLIC_IP
```

Update the system:

```bash
sudo dnf update -y
```

## 4. Install Docker

```bash
sudo dnf install docker -y
```

Start and enable Docker:

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Verify:

```bash
sudo docker --version
sudo systemctl status docker
```

Test Docker:

```bash
sudo docker run hello-world
```

## 5. Create Persistent Storage

Create a Docker volume:

```bash
sudo docker volume create nexus-data
```

Verify:

```bash
sudo docker volume ls
```

The volume stores Nexus configuration, logs, and repository data outside the container's writable layer.

## 6. Download Nexus Docker Image

```bash
sudo docker pull sonatype/nexus3:latest
```

Verify:

```bash
sudo docker images
```

## 7. Run Nexus Container

```bash
sudo docker run -d \
  --name nexus \
  --restart unless-stopped \
  -p 8081:8081 \
  -v nexus-data:/nexus-data \
  sonatype/nexus3:latest
```

### Command Explanation

| Option | Description |
|---|---|
| `docker run` | Creates and starts a container |
| `-d` | Runs in the background |
| `--name nexus` | Names the container |
| `--restart unless-stopped` | Restarts automatically unless manually stopped |
| `-p 8081:8081` | Maps host port 8081 to container port 8081 |
| `-v nexus-data:/nexus-data` | Mounts persistent storage |
| `sonatype/nexus3:latest` | Nexus Docker image |

## 8. Verify Installation

Check running containers:

```bash
sudo docker ps
```

Check logs:

```bash
sudo docker logs -f nexus
```

Wait for Nexus to complete startup. Initial startup can take several minutes.

Test the application:

```bash
curl -I http://localhost:8081
```

## 9. Retrieve Admin Password

Nexus generates a unique initial admin password.

Run:

```bash
sudo docker exec nexus cat /nexus-data/admin.password
```

Copy the generated password securely.

## 10. Access Nexus Dashboard

Open:

```text
http://YOUR_PUBLIC_IP:8081
```

Login:

| Field | Value |
|---|---|
| Username | admin |
| Password | Generated password |

Complete the initial setup wizard:

1. Change the admin password.
2. Configure anonymous access.
3. Finish the setup.
4. Open the Nexus dashboard.

## 11. Understand Repository Types

Nexus supports three commonly used repository types:

| Type | Description | Example |
|---|---|---|
| Hosted | Stores your own artifacts | Maven Releases |
| Proxy | Caches packages from remote repositories | Maven Central |
| Group | Combines multiple repositories | Maven Public |

### Maven Repository Examples

| Repository Name | Type |
|---|---|
| maven-releases | Hosted |
| maven-snapshots | Hosted |
| maven-central | Proxy |
| maven-public | Group |

## 12. Create Maven Repositories

Navigate to **Administration → Repositories → Create repository**.

### Maven Releases

- Select `maven2 (hosted)`.
- Name: `maven-releases`.
- Version policy: `Release`.
- Save.

### Maven Snapshots

- Select `maven2 (hosted)`.
- Name: `maven-snapshots`.
- Version policy: `Snapshot`.
- Save.

### Maven Central

- Select `maven2 (proxy)`.
- Name: `maven-central`.
- Remote storage:

```text
https://repo1.maven.org/maven2/
```

- Save.

### Maven Public

- Select `maven2 (group)`.
- Name: `maven-public`.
- Add these group members:
  - maven-releases
  - maven-snapshots
  - maven-central
- Save.

## 13. Useful Docker Commands

| Operation | Command |
|---|---|
| List containers | `sudo docker ps` |
| List all containers | `sudo docker ps -a` |
| View logs | `sudo docker logs nexus` |
| Follow logs | `sudo docker logs -f nexus` |
| Stop Nexus | `sudo docker stop --time=120 nexus` |
| Start Nexus | `sudo docker start nexus` |
| Restart Nexus | `sudo docker restart nexus` |
| Inspect container | `sudo docker inspect nexus` |
| List volumes | `sudo docker volume ls` |
| Check disk space | `df -h` |
| Check memory | `free -h` |

## 14. Troubleshooting

### Dashboard Not Opening

```bash
sudo docker ps -a
sudo docker logs --tail 100 nexus
sudo ss -lntp | grep 8081
```

Check the EC2 security group and confirm port 8081 is allowed from your IP.

### Container Restarting

```bash
sudo docker logs nexus
free -h
df -h
```

Check available memory and disk space.

### Admin Password Not Found

```bash
sudo docker exec nexus ls -l /nexus-data/
sudo docker exec nexus cat /nexus-data/admin.password
```

If initial setup has already been completed, use the password configured during setup.

## 15. Final Verification

- [ ] EC2 instance launched.
- [ ] Docker installed.
- [ ] Nexus image downloaded.
- [ ] Persistent volume created.
- [ ] Nexus container running.
- [ ] Port 8081 accessible.
- [ ] Admin password retrieved.
- [ ] Admin password changed.
- [ ] Maven repositories configured.

## Official References

- [Sonatype Nexus Repository Documentation](https://help.sonatype.com/en/sonatype-nexus-repository.html)
- [Official Docker Image](https://hub.docker.com/r/sonatype/nexus3)
- [Sonatype Docker GitHub Repository](https://github.com/sonatype/docker-nexus3)

**Result:** Nexus Repository 3 is installed and accessible through the browser on AWS EC2 using Docker.