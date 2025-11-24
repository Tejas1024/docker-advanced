# 4_docker_networks_types.md

# 🌐 Docker Networking — Bridge, Host, None

---

## Overview

Every container runs inside a network. Networks define how containers communicate with each other and the outside world.

**Three main types:**
1. Bridge Network
2. Host Network
3. None Network

---

## 1️⃣ Bridge Network (Default or Custom)

This is the default network Docker creates.

### Characteristics:
- Each container gets its own private IP address inside Docker's subnet.
- Containers in the same bridge can communicate using IP or name (custom bridge).
- Containers outside the bridge (host or another bridge) cannot directly communicate.

### Commands:
Create your own bridge network
docker network create my-bridge

Create container inside that network
docker run -itd --name c1 --network my-bridge ubuntu

Install ping to check connectivity
apt install iputils-ping -y

text

### Task Example:
1. Create a bridge network with a container.
2. Create another container in host network.
3. Try to connect both — they cannot ping each other (isolated networks).

---

## 2️⃣ Host Network

The container **shares the host machine's network stack**.

### Characteristics:
- Container does NOT get its own IP address.
- Uses the same IP as your computer (host).
- No network isolation — container and host share ports.

### Command:
docker run --network host <image_name>

 

### Example:
If your system IP is `192.168.1.10`, the container also uses `192.168.1.10`.

### Use Cases:
- Performance optimization.
- When container must use same network config as host (monitoring tools, servers).

### Limitation:
Two containers cannot use the same port on host simultaneously.

---

## 3️⃣ None Network

The container is **completely isolated** from all networks.

### Characteristics:
- Cannot access the internet.
- Cannot communicate with other containers.
- Fully isolated.

### Command:
docker run --network none <image_name>

 

### Use Cases:
- Security testing.
- Running standalone processes.

---

## 🔍 Quick Comparison Table

| Network Type | Communication              | IP Address      | Use Case                     | Command                           |
|--------------|----------------------------|-----------------|------------------------------|-----------------------------------|
| Bridge       | Container ↔ Container      | Own private IP  | Default/custom network apps  | docker run --network bridge <img> |
| Host         | Shares host's network      | Same as host    | High-performance tools       | docker run --network host <img>   |
| None         | No communication           | No network      | Security/isolated runs       | docker run --network none <img>   |

---

## 📌 Example Image Reference:
eclipse-temurin:17-jre-alpine

text
Lightweight Java runtime environment (JRE) Docker image based on Alpine Linux using Eclipse Temurin (OpenJDK 17).  
Commonly used for efficient Java application containers.

---

## ✅ In Summary:
- **Bridge:** Isolated private network (default)
- **Host:** Shares your computer's network
- **None:** No network at all
- Test connectivity using `ping` after installing `iputils-ping`