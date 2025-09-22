# 🎵 Spotify Clone Backend

## Introduction:
A learning project that mimics some core features of Spotify, built with Spring Boot 3 and modern best practices.

### ✨ Features
- 🔐 Authentication & Authorization — Login/Signup via Auth0 using Spring Security (OAuth2 Client).
- 🎶 Song Management — Browse playlists, search songs.
- ❤️ Favorites — Like/unlike songs.
- ▶️ Playback — Stream and play songs.

## 🛠️ Tech Stack
- **Java 21 + Spring Boot 3** — Backend framework.
- **PostgreSQL** — Database. (Database schema migrations **Liquibase**).
- **Spring Security 6** + **spring-oauth2-client** — **integrated with Auth0 (IdP)**.
- **Hexagonal architecture** — following Domain-Driven Design principles.
- **Docker Compose** — For local setup.

## 🧪 How to Run

### Prerequisites
- Clone this repository.
- IntelliJ IDE (recommended).
- JDK 21.
- Maven.
- Docker-Desktop.

### Running resource - (Windows)

1. Clone the repository:
```sh
  git clone https://github.com/vanhaidl93/spotify-clone-back
  cd spotify-clone-back
```

2. Start required services with Docker Compose:
```sh
  docker-compose up -d
```
3. Create the application schema in PostgreSQL, 'spotify' database:
```sh
  docker exec -it postgres-whatsapp psql -U root -d whatsapp -c "CREATE SCHEMA spotify_clone;"
```
4. Configure Auth0:
- update **.env** file (mapped to **application.yml**):
- Register an application in Auth0 Dashboard: [Quickstarts](https://auth0.com/docs/quickstart/webapp/java-spring-boot/interactive)

```sh
    #Okta - application.yml
    okta:
      oauth2:
        issuer: ${AUTH0_ISSUER}
        client-id: ${AUTH0_CLIENT_ID}
        client-secret: ${AUTH0_CLIENT_SECRET}
```
5. Build the project with Maven:
```sh
    mvn clean package -DskipTests
```
6. Run the application:
```sh
  java "-Duser.timezone=UTC" "-Dspring.profiles.active=local" -jar target/spotify-clone-back-0.0.1-SNAPSHOT.jar
```

## 📌 Notes
- This project is educational and not production-ready.
- Requires a valid Auth0 application for Authorization Code Grant Flow.


