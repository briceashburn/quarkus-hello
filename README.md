# Quarkus Hello World

A Java 21 Quarkus REST service. Its `GET /hello` endpoint returns a plain-text greeting.

## Requirements

- Java 21 JDK

The Maven wrapper is included.

## Run in development mode

```sh
./mvnw quarkus:dev
```

Open <http://localhost:8080/hello>. Quarkus Dev UI is available at <http://localhost:8080/q/dev/>.

## Build and test

```sh
./mvnw test
./mvnw package
```

Run the packaged application with:

```sh
java -jar target/quarkus-app/quarkus-run.jar
```
