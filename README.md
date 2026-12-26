# Microservices Architecture

Docker Compose configuration for running the microservices application.

## Repositories

Clone all repositories into the same parent directory:

- https://github.com/lilgiz23/api-gateway
- https://github.com/lilgiz23/config-server
- https://github.com/lilgiz23/discovery-server
- https://github.com/lilgiz23/user-service
- https://github.com/lilgiz23/notification-service
- https://github.com/lilgiz23/config-repo
- https://github.com/lilgiz23/microservices

Expected directory structure:

    IdeaProjects/
    ├── api-gateway/
    ├── config-server/
    ├── discovery-server/
    ├── user-service/
    ├── notification-service/
    ├── config-repo/
    └── microservices/

## Requirements

- Java 25
- Maven
- Docker Desktop
- Docker Compose

## Configuration

Go to the microservices directory:

    cd ~/IdeaProjects/microservices

Create a local environment file:

    cp .env.example .env

Set POSTGRES_PASSWORD in .env to a secure local password.

MAIL_USERNAME and MAIL_PASSWORD can remain empty if email delivery is not configured.

Do not commit .env to Git.

## Build services

Before building Docker images, package each Spring Boot application:

    cd ~/IdeaProjects/api-gateway && mvn package -DskipTests
    cd ~/IdeaProjects/config-server && mvn package -DskipTests
    cd ~/IdeaProjects/discovery-server && mvn package -DskipTests
    cd ~/IdeaProjects/user-service && mvn package -DskipTests
    cd ~/IdeaProjects/notification-service && mvn package -DskipTests

The config-repo project contains external configuration files and does not require Maven packaging.

## Kafka data volume

The Compose configuration uses an external Docker volume named kafka-infrastructure_kafka_data.

On a new machine, create it once:

    docker volume create kafka-infrastructure_kafka_data

Do not remove this volume if you want to preserve Kafka data.

## Start the application

From the microservices directory:

    cd ~/IdeaProjects/microservices
    docker compose up -d --build

Check container status:

    docker compose ps

## Service endpoints

| Service | URL |
|---|---|
| API Gateway | http://localhost:8082 |
| User API | http://localhost:8082/api/users |
| Eureka Discovery Server | http://localhost:8761 |
| Config Server | http://localhost:8888 |
| PostgreSQL | localhost:5433 |
| Kafka | localhost:9092 |

## Stop the application

    docker compose down

This stops and removes containers but preserves named volumes and application data.

Do not use docker compose down -v if you want to keep PostgreSQL and Kafka data.
