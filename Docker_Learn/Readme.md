If you have an **AWS EC2 Linux instance**, you can install Docker on it and then run containers directly from the EC2 terminal.

Assuming your EC2 instance is **Amazon Linux 2023**, follow these steps.

### 1. Connect to your AWS instance

Using SSH/Bitvise, connect to your EC2 instance.

Then check the OS:

```bash
cat /etc/os-release
```

### 2. Install Docker

For **Amazon Linux 2023**:

```bash
sudo dnf update -y
sudo dnf install docker -y
```

Start Docker:

```bash
sudo systemctl start docker
```

Enable Docker automatically after reboot:

```bash
sudo systemctl enable docker
```

Check status:

```bash
sudo systemctl status docker
```

You should see:

```text
Active: active (running)
```

### 3. Allow your user to run Docker

Otherwise you may need `sudo` for every Docker command.

```bash
sudo usermod -aG docker $USER
```

Then log out and reconnect to the EC2 instance.

Check:

```bash
docker --version
```

and:

```bash
docker ps
```

### 4. Test Docker

Run the standard Hello World container:

```bash
docker run hello-world
```

If it works, you'll see a message similar to:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

---

## 5. Run an actual Docker container

For example, run Nginx:

```bash
docker run -d -p 80:80 --name mynginx nginx
```

Check:

```bash
docker ps
```

You should see:

```text
CONTAINER ID   IMAGE   PORTS
xxxxxxx        nginx   0.0.0.0:80->80/tcp
```

### 6. Access Nginx from your browser

In the EC2 **Security Group**, add an inbound rule:

```text
Type: HTTP
Port: 80
Source: 0.0.0.0/0
```

Then open:

```text
http://YOUR_EC2_PUBLIC_IP
```

You should see the Nginx welcome page.

---

## 7. Useful Docker commands

```bash
docker ps
```

Running containers.

```bash
docker ps -a
```

All containers.

```bash
docker images
```

Downloaded images.

```bash
docker stop mynginx
```

Stop container.

```bash
docker start mynginx
```

Start it again.

```bash
docker restart mynginx
```

Restart.

```bash
docker rm mynginx
```

Remove container.

```bash
docker rmi nginx
```

Remove image.

```bash
docker logs mynginx
```

View container logs.

---

### If your goal is DevOps/Jenkins

Since you're practicing **Jenkins on Windows → AWS Linux**, a very useful setup would be:

```text
Windows
   │
   │ Jenkins
   │
   ▼
AWS EC2 Linux
   │
   ├── Docker
   │     ├── Container 1
   │     ├── Container 2
   │     └── Container 3
   │
   └── Application
```

Then Jenkins can execute a deployment script on the EC2 instance such as:

```bash
docker pull myapp:latest
docker stop myapp || true
docker rm myapp || true
docker run -d -p 8080:8080 --name myapp myapp:latest
```


Docker commands use **flags (options)** to modify their behaviour. Flags usually start with `-` (short form) or `--` (long form).

Here is a practical Docker flag cheat sheet for DevOps learning and interviews.

# **1. Docker run flags**

Syntax:

```bash
docker run [OPTIONS] IMAGE [COMMAND]
```

| Flag           | Description                               | Example                                                     |
| -------------- | ----------------------------------------- | ----------------------------------------------------------- |
| `-d`           | Run container in background               | `docker run -d nginx`                                       |
| `-it`          | Interactive terminal                      | `docker run -it ubuntu bash`                                |
| `-i`           | Keep STDIN open                           | `docker run -i ubuntu`                                      |
| `-t`           | Allocate terminal                         | `docker run -t ubuntu`                                      |
| `-p`           | Map host port to container port           | `docker run -p 8080:80 nginx`                               |
| `-P`           | Publish all exposed ports                 | `docker run -P nginx`                                       |
| `--name`       | Assign container name                     | `docker run --name web nginx`                               |
| `--rm`         | Automatically remove container after exit | `docker run --rm ubuntu`                                    |
| `-e`           | Set environment variable                  | `docker run -e ENV=prod nginx`                              |
| `--env-file`   | Load environment variables from file      | `docker run --env-file .env nginx`                          |
| `-v`           | Mount volume or directory                 | `docker run -v mydata:/data nginx`                          |
| `--mount`      | Specify mount configuration               | `docker run --mount type=volume,src=mydata,dst=/data nginx` |
| `--network`    | Connect to a network                      | `docker run --network bridge nginx`                         |
| `--restart`    | Set restart policy                        | `docker run --restart always nginx`                         |
| `--memory`     | Set memory limit                          | `docker run --memory=512m nginx`                            |
| `--cpus`       | Limit CPU usage                           | `docker run --cpus=1.5 nginx`                               |
| `-u`           | Specify user                              | `docker run -u 1000 nginx`                                  |
| `-w`           | Set working directory                     | `docker run -w /app ubuntu`                                 |
| `--privileged` | Give extended container privileges        | `docker run --privileged ubuntu`                            |

# **2. Docker images flags**

| Flag         | Description                              | Example                          |
| ------------ | ---------------------------------------- | -------------------------------- |
| `-a`         | Show all images (including intermediate) | `docker images -a`               |
| `-q`         | Display only image IDs                   | `docker images -q`               |
| `--no-trunc` | Show complete image IDs                  | `docker images --no-trunc`       |
| `-f`         | Filter results                           | `docker images -f dangling=true` |

# **3. Docker ps flags**

| Flag         | Description                   | Example                       |
| ------------ | ----------------------------- | ----------------------------- |
| `-a`         | Show all containers           | `docker ps -a`                |
| `-q`         | Show only container IDs       | `docker ps -q`                |
| `-l`         | Show latest created container | `docker ps -l`                |
| `-n`         | Show last N containers        | `docker ps -n 5`              |
| `-s`         | Display container sizes       | `docker ps -s`                |
| `-f`         | Filter containers             | `docker ps -f status=running` |
| `--no-trunc` | Show complete IDs             | `docker ps --no-trunc`        |

# **4. Docker exec flags**

Used to execute commands inside a running container.

| Flag  | Description               | Example                                |
| ----- | ------------------------- | -------------------------------------- |
| `-i`  | Keep STDIN open           | `docker exec -i nginx bash`            |
| `-t`  | Allocate terminal         | `docker exec -t nginx bash`            |
| `-it` | Interactive terminal      | `docker exec -it nginx bash`           |
| `-u`  | Execute as specified user | `docker exec -u root nginx whoami`     |
| `-w`  | Set working directory     | `docker exec -w /tmp nginx pwd`        |
| `-d`  | Run command in background | `docker exec -d nginx touch /tmp/test` |

# **5. Docker build flags**

Syntax:

```bash
docker build [OPTIONS] PATH
```

| Flag          | Description                             | Example                                    |
| ------------- | --------------------------------------- | ------------------------------------------ |
| `-t`          | Assign image name and tag               | `docker build -t myapp:v1 .`               |
| `-f`          | Specify Dockerfile                      | `docker build -f Dockerfile.dev .`         |
| `--no-cache`  | Disable build cache                     | `docker build --no-cache -t myapp .`       |
| `--pull`      | Always attempt to pull newer base image | `docker build --pull -t myapp .`           |
| `--build-arg` | Pass build-time variable                | `docker build --build-arg VERSION=1 .`     |
| `-q`          | Suppress build output except image ID   | `docker build -q -t myapp .`               |
| `--target`    | Build a specific stage                  | `docker build --target builder -t myapp .` |

# **6. Docker logs flags**

| Flag      | Description            | Example                         |
| --------- | ---------------------- | ------------------------------- |
| `-f`      | Follow live logs       | `docker logs -f nginx`          |
| `-t`      | Show timestamps        | `docker logs -t nginx`          |
| `--tail`  | Show last N lines      | `docker logs --tail 50 nginx`   |
| `--since` | Show logs since a time | `docker logs --since 10m nginx` |
| `--until` | Show logs until a time | `docker logs --until 5m nginx`  |

# **7. Docker volume flags**

| Flag | Description               | Example                             |
| ---- | ------------------------- | ----------------------------------- |
| `-f` | Specify filter            | `docker volume ls -f dangling=true` |
| `-q` | Display only volume names | `docker volume ls -q`               |

# **8. Docker network flags**

| Flag        | Description            | Example                                              |
| ----------- | ---------------------- | ---------------------------------------------------- |
| `-d`        | Specify network driver | `docker network create -d bridge mynet`              |
| `--subnet`  | Specify subnet         | `docker network create --subnet 172.20.0.0/16 mynet` |
| `--gateway` | Specify gateway        | `docker network create --gateway 172.20.0.1 mynet`   |
| `-f`        | Filter networks        | `docker network ls -f driver=bridge`                 |

# **9. Docker system flags**

| Flag        | Description                          | Example                         |
| ----------- | ------------------------------------ | ------------------------------- |
| `-a`        | Show all disk usage data             | `docker system df -a`           |
| `-f`        | Force operation without confirmation | `docker system prune -f`        |
| `--volumes` | Include unused volumes in prune      | `docker system prune --volumes` |

Be careful: `docker system prune` deletes unused Docker resources.

# **10. Important short flags to remember**

| Flag | Meaning                                           |
| ---- | ------------------------------------------------- |
| `-a` | All                                               |
| `-d` | Detached / background (context-dependent)         |
| `-f` | Follow, file, filter or force (context-dependent) |
| `-i` | Interactive                                       |
| `-t` | Terminal, tag or timestamps (context-dependent)   |
| `-p` | Port                                              |
| `-P` | Publish all exposed ports                         |
| `-q` | Quiet output                                      |
| `-v` | Volume                                            |
| `-e` | Environment variable                              |
| `-u` | User                                              |
| `-w` | Working directory                                 |

docker COMMAND --help
