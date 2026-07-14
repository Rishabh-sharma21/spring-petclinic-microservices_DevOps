# Maven and pom.xml Quick Reference Guide

This document serves as a brief guide to Maven, the structure of `pom.xml`, and a summary of the Docker build profiles that were configured in this project.

---

## 1. What is Maven?
**Apache Maven** is a build automation and project management tool primarily used for Java applications. It addresses three main issues:
1. **Dependency Management**: Automatically downloads, updates, and manages external libraries (JARs) your project needs from a central repository.
2. **Standard Directory Layout**: Enforces a uniform project structure (e.g., source code always goes in `src/main/java`, configurations in `src/main/resources`).
3. **Build Lifecycle**: Provides standard commands to compile, test, package, and deploy software.

---

## 2. Structure of `pom.xml`
**POM** stands for **Project Object Model**. The `pom.xml` file is an XML file at the root of a Maven project containing all the configuration details Maven needs.

### Key Components

#### A. GAV Coordinates (Project Identifier)
Every project uniquely identifies itself using three coordinates:
* **`groupId`**: The organization or package name (e.g., `org.springframework.samples`).
* **`artifactId`**: The name of the project/module (e.g., `spring-petclinic-microservices`).
* **`version`**: The current version of the project (e.g., `4.0.1`).

#### B. Dependencies
External libraries are declared inside the `<dependencies>` block. Maven automatically retrieves them:
```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```
*Note: In multi-module projects, `<dependencyManagement>` defines the dependency versions in the parent POM so child modules do not have to declare them individually.*

#### C. Properties (Variables)
Used to define reusable values (like version numbers) in one place:
```xml
<properties>
    <java.version>17</java.version>
    <spring-cloud.version>2025.1.0</spring-cloud.version>
</properties>
```

#### D. Build & Plugins
Plugins extend Maven’s capabilities (like packaging executable JARs or running custom tasks):
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

#### E. Modules (Multi-module Projects)
Root POMs list their sub-modules (sub-projects) so Maven can build them in the correct dependency order:
```xml
<modules>
    <module>spring-petclinic-customers-service</module>
    <module>spring-petclinic-vets-service</module>
</modules>
```

---

## 3. Common Maven Commands (The Lifecycle)
Maven builds are executed through sequential phases. Running a phase executes all phases prior to it in the sequence:

* `mvn clean`: Deletes the `target/` directory (removes previous build outputs).
* `mvn compile`: Compiles the source code of the project.
* `mvn test`: Runs unit tests using testing frameworks.
* `mvn package`: Takes the compiled code and packages it into a distributable format (like a `.jar` file).
* `mvn install`: Packages and installs the `.jar` to your local machine's cache folder (`~/.m2/repository`) so other local projects can use it.

---

## 4. What was the use of Docker Building Profiles in `pom.xml`?

A Maven **Profile** is used to customize the build process for different target environments. 

In this project, the **`buildDocker`** profile in the parent `pom.xml` was used to:
1. **Automate Docker Image Building**: Running `./mvnw clean install -PbuildDocker` would compile the code, create the executable `.jar` files, and automatically invoke the local Docker daemon to build a container image for each microservice using the central `Dockerfile`.
2. **Parameterize the Build**: It supplied variables like the image prefix name, target OS platform (e.g., `linux/amd64`), and port mapping parameters to the Docker command.

### Why did we remove it?
For manual deployment and learning:
- It eliminates the requirement of having **Docker installed and running** on your system whenever you want to compile and build the Java code.
- Maven now solely generates the standard, run-anywhere Java JAR files inside the `target/` directory of each microservice. You can run them manually using `java -jar <filename>.jar`.

---

## 5. Full Pipeline: Maven Build → GitHub Actions → Kubernetes

There are **3 stages** in a typical DevOps pipeline for this project.

---

### Stage 1: Build with Maven (Local / CI Server)

**Step 1** — Compile and test all microservices:
```bash
./mvnw clean package
```

**Step 2** — Build Docker images using the `buildDocker` profile:
```bash
./mvnw clean install -PbuildDocker
```
This uses the `Dockerfile` to wrap each `.jar` into a container image.

**Step 3** — Push Docker images to a container registry (Docker Hub, AWS ECR, etc.):
```bash
docker push springcommunity/spring-petclinic-customers-service:4.0.1
```

---

### Stage 2: GitHub Actions CI/CD Pipeline (Automation)

GitHub Actions listens for events (like a `git push`) and automates the above steps. A typical pipeline YAML (`.github/workflows/maven-build.yml`) looks like:

```yaml
name: Build and Deploy

on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'

      - name: Build with Maven
        run: ./mvnw clean package

      - name: Docker Login
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build & Push Docker Images
        run: ./mvnw clean install -PbuildDocker
```

> `${{ secrets.DOCKER_USERNAME }}` are **GitHub Secrets** — credentials stored securely in your repository settings, never hardcoded in code.

---

### Stage 3: Deploy to Kubernetes

**Step 1** — Connect kubectl to your cluster:
```bash
kubectl config use-context my-cluster
```

**Step 2** — Deploy using Helm (the `deploy/helm` folder we deleted contained these charts):
```bash
helm install spring-petclinic ./deploy/helm/spring-petclinic --set image.tag=4.0.1
```

**Step 3** — Verify pods are running:
```bash
kubectl get pods
kubectl get services
```

---

### How All 3 Stages Connect

```
Developer pushes code
        │
        ▼
  GitHub Actions
  ┌─────────────────────────────┐
  │ 1. ./mvnw clean package     │  ← Maven compiles & tests
  │ 2. docker build + push      │  ← Docker image sent to registry
  │ 3. helm upgrade             │  ← Kubernetes redeploys new version
  └─────────────────────────────┘
        │
        ▼
  Kubernetes Cluster
  (All 8 microservices running as Pods)
```


