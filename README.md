# AddressBook

Simple Spring Boot application that manages books.

## Prerequisites

- Java 21
- Docker for the PostgreSQL integration tests and image builds
- PostgreSQL for running the application locally. The default connection is `localhost:5432/polardb_catalog`.

## Build and run

Build the executable JAR and run the tests with the included Gradle wrapper.

```bash
./gradlew clean build
```

Build just the executable JAR under `build/libs/`.

```sh
./gradlew clean bootJar
```

Run the application from Gradle. `bootRun` activates the `testdata` profile, which replaces the books in the configured database with sample data.

```bash
./gradlew bootRun
```

To run the packaged application, use `java -jar build/libs/AddressBook-0.0.1-SNAPSHOT.jar`.

The app starts by default on port 8080.

## List books

```bash
curl -i -X GET 'http://localhost:9001/books | jq'
```

## Add a book

```bash
curl -i -X POST 'http://localhost:9001/books' \
  -H 'Content-Type: application/json' \
  -d '{"isbn":"9780140328721","title":"Matilda","author":"Roald Dahl","price":12.99,"version":0}'
```

The ISBN must contain 10 or 13 digits, the title and author must be nonblank, and the price must be greater than zero. A successful request returns `201 Created` and the saved book as JSON.

## Running tests

Run all tests with Docker running.

```bash
./gradlew test
```

## Deployment (Docker-only)

Build the Docker image.

```bash
./gradlew bootBuildImage
```

Run the image:

```bash
docker run --rm -p 8080:8080 address-book:local
```

Load docker image into minikube:

```bash
docker save catalog-service:latest | minikube -p polar image load -
minikube -p polar image ls | grep catalog-service
```

```bash
curl http://localhost:9001/actuator/health/liveness | jq
```

```bash
curl http://localhost:9001/actuator/health/readiness | jq
```