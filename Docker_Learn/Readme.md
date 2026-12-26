Yes. If you have an **AWS EC2 Linux instance**, you can install Docker on it and then run containers directly from the EC2 terminal.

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

If you're using **Ubuntu instead of Amazon Linux**, tell me your EC2 OS (`cat /etc/os-release` output), and I can give you the exact Docker installation + **Jenkins → EC2 → Docker deployment** steps.