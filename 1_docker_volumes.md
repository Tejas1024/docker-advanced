# 1_docker_volumes.md

# 🐳 Docker Volumes — Persistent Data in Docker

---

## 🔹 Why We Need Volumes

By default, data inside a container is **lost when the container is deleted**.

Volumes allow you to:
- Store and share data between containers.
- Preserve data even after containers are removed.
- Provide persistent storage managed by Docker.

---

## ⚙️ Docker Storage Options

- **Volume** (managed by Docker — preferred)
- **Bind Mount** (maps local folder into container)

---

## 🧱 Volumes — Basic Commands

### 1. Create a Volume
docker volume create <volume_name>

 
Creates a new named volume.

### 2. List All Volumes
docker volume ls

 
Shows all existing volumes.

### 3. Inspect a Volume
docker volume inspect <volume_name>

 
Shows detailed info (path, containers using it).

### 4. Remove a Volume
docker volume rm <volume_name>

 
Deletes a specific volume.

**Note:** Stop and remove all attached containers first.

### 5. Attach Volume to Container
docker run -it -v <volume_name>:<container_path> <image_name>

 

**Example:**
docker run -it -v vol1:/demo ubuntu

 
Mounts `vol1` inside `/demo` folder of the container.

---

## 🧠 Concept Example

File: `a1.txt` stored in `vol1`

Attach `vol1` to two containers:
- Container 1 (con1): `/demo/a1.txt`
- Container 2 (con2): `/app/a1.txt`

**Result:**  
If `a1.txt` is modified in con1, the same change appears in con2 (shared storage).

---

## 💡 Real-World Use Cases

- Databases (MySQL, PostgreSQL) store data in volumes.
- Web servers store uploaded files in shared volumes.
- Containers share logs or configs via volumes.

---

## ⚙️ Access Container Terminal

docker exec -it <container_name> /bin/bash

 
Opens bash shell inside the container.  
Useful to check files or run commands interactively.

---

## ⚠️ Important Note

Before deleting a volume:
1. Stop all containers using it.
2. Remove them with `docker rm`.
3. Finally, remove the volume with `docker volume rm`.

---

## 🧱 Bind Mounts

### What They Are
Link a local system folder directly to a container folder.  
Changes in one immediately appear in the other.

### Command
docker run -it -v <local_path>:<container_path> <image_name>

 

**Example:**
docker run -it -v D:\mydata:/app ubuntu

 
Maps local folder `D:\mydata` to `/app` inside container.

- Edit locally → instantly updates in container.
- Modify in container → instantly visible locally.

---

## ⚖️ Volume vs Bind Mount

| Feature       | Volume                    | Bind Mount           |
|---------------|--------------------------|----------------------|
| Managed by    | Docker                   | User (host system)   |
| Path          | Docker-managed location  | Specific host path   |
| Portability   | Portable                 | Host-dependent       |
| Use case      | Persistent data          | Dev/test local       |

---

## ✅ Quick Summary Table

| Term                 | Purpose                    | Example                              |
|----------------------|----------------------------|--------------------------------------|
| docker volume create | Create a volume            | docker volume create data_vol        |
| docker volume ls     | List volumes               | docker volume ls                     |
| docker volume inspect| View details               | docker volume inspect data_vol       |
| docker volume rm     | Delete volume              | docker volume rm data_vol            |
| -v (volume)          | Attach volume to container | docker run -v vol1:/app ubuntu       |
| -v (bind mount)      | Mount local folder         | docker run -v D:\data:/app ubuntu    |
| docker exec -it      | Open terminal in container | docker exec -it con1 /bin/bash       |
