# 2_docker_networks_basics.md

# 🌐 Docker Network — Introduction

---

## 🔹 What is Docker Network?

A Docker network allows containers to:
- Communicate with each other,
- Communicate with the host system,
- Communicate with the internet.

Networks help you create **isolated or connected environments** for containers.

---

## 🔹 Types of Docker Networks

Docker provides **3 main types:**
1. Bridge Network (default)
2. Host Network
3. None Network

---

## 🧱 Bridge Network

- Default network created automatically by Docker.
- When you run a container without specifying a network, Docker uses this.
- Containers on the same bridge can communicate using container names.
- Provides network isolation from the host system.

---

## 🧩 Basic Network Commands

### 1. Create a New Network
docker network create -d <driver-name> <new-network-name>

text
- `-d` specifies the driver (bridge, overlay, etc.)

**Example:**
docker network create -d bridge mynetwork

text

### 2. List All Networks
docker network ls

text
Shows all existing networks (bridge, host, none, custom).

### 3. Inspect a Network
docker network inspect <network-name>

text
Shows connected containers, IP ranges, and configurations.

### 4. Connect Container to Network
docker network connect <network-name> <container-name>

text

**Or directly when running:**
docker run --name <container-name> --network <network-name> <image-name>

text

### 5. Disconnect Container from Network
docker network disconnect <network-name> <container-name>

text

### 6. Delete a Network
docker network rm <network-name>

text
**Note:** Cannot delete if containers are still connected.

---

## 🔸 Network Types Summary

| Network Type | Description                                        |
|--------------|-----------------------------------------------------|
| Bridge       | Default; containers communicate within same network |
| Host         | Shares host's network directly (no isolation)       |
| None         | No networking; container completely isolated        |

---

## ✅ In short:
Docker Networks provide flexible container communication — you can isolate, connect, or manage how containers talk to each other or the outside world.
