# 3_docker_networks_scenarios.md

# 🌐 Docker Container Communication — Scenarios

---

## 1️⃣ Connecting Containers in Default Bridge Network

When you create containers without specifying a network, Docker connects them to the **default bridge network**.

**Example Setup:**
- Container 1 → nginx-c1 → 172.17.0.2
- Container 2 → ubuntu-c1 → 172.17.0.3

### Important Limitation:
- ❌ **Cannot ping using container name**
- ✅ **Can ping using IP address only**

---

## Making Containers Long-Running

By default, containers stop quickly after execution.  
To keep them running:

docker run -itd <image_name>

 
- `-i` = interactive mode
- `-t` = attach terminal
- `-d` = run in background (detached)

---

## Installing Ping Utility in Container

apt update && apt install iputils-ping -y

 
This installs the ping command for connectivity checks.

---

## Checking Default Bridge Network Containers

docker network inspect bridge

 
Lists all containers connected to the default Docker bridge.

---

## 🧠 Note:
- Default bridge network allows ping **only by IP**, not by container name.
- This limits easy communication when using names.

---

## 2️⃣ Create Custom Network & Attach Containers

To solve the naming limitation, create a **custom bridge network**.

### Steps:

**Step 1: Create Network**
docker network create my-network

 

**Step 2: Run Containers in That Network**
docker run -itd --name n1 --network my-network ubuntu
docker run -itd --name n2 --network my-network ubuntu

 

**Example Setup:**
- Container n1 → 172.18.0.2
- Container n2 → 172.18.0.3
- Network → my-network

---

## Key Difference

| Feature                           | Default Bridge | Custom Bridge    |
|-----------------------------------|----------------|------------------|
| Ping using container name         | ❌ Not possible | ✅ Possible       |
| Ping using IP address             | ✅ Yes         | ✅ Yes            |
| Better isolation and naming       | ❌             | ✅               |
| Use case                          | Quick testing  | Real applications |

---

## 🧠 Important Note:
- **Default bridge** = ping only by IP.
- **Custom bridge** = ping by both container name and IP.
- This is crucial for multi-container apps (microservices) where containers reference each other by name (db, backend, frontend).

---

## ✅ Summary:
- Default bridge = limited communication
- Custom bridge = flexible, name-based communication
- Use `docker network create` and `--network` flag for efficient container management.