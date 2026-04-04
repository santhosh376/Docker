# Docker

Minimal Spring Boot web service used as a sample for building and running a JAR in Docker.

## Stack

- **Java** 21
- **Spring Boot** 3.3.3 (`spring-boot-starter-web`)
- **Build** Maven (`org.example:Docker`, version `0.0.1-SNAPSHOT`)

## API

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/test/{name}` | Returns the `{name}` path segment as plain text |

Default server port is **8080** (Spring Boot default).

Example:

```bash
curl http://localhost:8080/test/hello
# Response: hello
```

## Run locally

Prerequisites: JDK 21 and Maven (or use the included `./mvnw`).

```bash
./mvnw spring-boot:run
```

Or build and run the JAR:

```bash
./mvnw clean package
java -jar target/Docker-0.0.1-SNAPSHOT.jar
```

## Tests

```bash
./mvnw test
```

The test suite includes a Spring context load smoke test (`DockerApplicationTests`).

## Docker

The `Dockerfile` expects the packaged JAR to exist at `target/Docker-0.0.1-SNAPSHOT.jar`. Build the app first, then build the image:

```bash
./mvnw clean package
docker build -t docker-app:local .
docker run --rm -p 8080:8080 docker-app:local
```

The image uses [Eclipse Temurin 21](https://adoptium.net/) and runs `java -jar app.jar`.

## Screenshots

### Docker Hub repository

[![Docker Hub repository santhu1402/docker — overview and tags](images/docker-hub-repository.png)](https://hub.docker.com/r/santhu1402/docker)

### Docker Desktop — local images

![Docker Desktop Images tab showing local image tags for santhu1402/docker](images/docker-images-local.png)

### Docker Desktop — containers

![Docker Desktop Containers tab showing a running container and port mapping 8080:8080](images/docker-container-running.png)

## Project layout

```
src/main/java/org/example/docker/
├── DockerApplication.java          # Spring Boot entry point
└── controller/
    └── SimpleController.java       # REST controller under /test
src/main/resources/
└── application.properties          # spring.application.name=Docker
src/test/java/org/example/docker/
└── DockerApplicationTests.java
```

## Reference

Spring Boot and Maven pointers are in [HELP.md](HELP.md).
