# 5_docker_multistage_build.md

# 🐳 Docker Multi-Stage Build

---

## 🍰 Concept Analogy

Baking a cake:
- **Stage 1 (Build):** Mix & bake with all ingredients (lots of waste)
- **Stage 2 (Production):** Decorate & serve only the finished cake

**Similarly in Docker:**
- **Build Stage:** Compile code, install dependencies
- **Production Stage:** Copy only final output (no unnecessary tools)

---

## Why Multi-Stage?

### Without Multi-Stage:
- Image includes build tools, libraries, dependencies
- Image size: **~750 MB** (very large)

### With Multi-Stage:
- Build and production steps separated
- Only required files are copied
- Image size: **Much smaller** (clean and efficient)

---

## 🔧 Multi-Stage Build Flow

| Stage          | Description               | Example                          |
|----------------|---------------------------|----------------------------------|
| **Build Stage**    | Install dependencies, compile code | FROM ubuntu AS build         |
| **Production Stage** | Copy compiled output, run app     | FROM eclipse-temurin:17-jre-alpine |

---

## 📜 Example Dockerfile

========== STAGE 1: BUILD ==========
FROM ubuntu AS build
WORKDIR /app
COPY . /app
RUN apt update && apt install openjdk-17-jdk -y && javac Test.java

========== STAGE 2: PRODUCTION ==========
FROM eclipse-temurin:17-jre-alpine
WORKDIR /demo
COPY --from=build /app/Test.class /demo
CMD ["java", "Test"]

 

---

## 🏗️ Dockerfile Explanation

### Build Stage
FROM ubuntu AS build
WORKDIR /app
COPY . /app
RUN apt update && apt install openjdk-17-jdk -y && javac Test.java

 
- Sets up build environment
- Installs Java compiler
- Compiles the Java code
- Includes all build tools (will be discarded)

### Production Stage
FROM eclipse-temurin:17-jre-alpine
WORKDIR /demo
COPY --from=build /app/Test.class /demo
CMD ["java", "Test"]

 
- Uses lightweight runtime image
- Copies **only** compiled `.class` file from build stage
- Runs the final Java program
- No build tools included

---

## ✅ Results & Benefits

- ✅ Final image is **much smaller** (lightweight)
- ✅ Contains **only runtime dependencies**
- ✅ **Faster deployment** to production
- ✅ **Less storage usage**
- ✅ Cleaner, more efficient images

---

## 🧠 Key Concepts

| Concept        | Meaning                                          |
|----------------|--------------------------------------------------|
| AS build       | Names the first stage "build"                    |
| --from=build   | Copies files from the build stage                |
| alpine         | Lightweight base image (~5 MB)                   |
| JRE            | Java Runtime Environment (executes Java apps)   |

---

## 📊 Image Size Comparison

| Approach              | Size    | Reason                              |
|-----------------------|---------|-------------------------------------|
| Single Stage (ubuntu) | ~750 MB | Includes compiler + build tools     |
| Multi-Stage          | ~200 MB | Only runtime components            |

---

## ✅ In Summary:

**Docker Multi-Staging = Multiple build steps → Single lightweight final image**

Just like separating concerns (frontend, backend, database), multi-stage builds organize and optimize Docker image creation by keeping only what's needed for production.