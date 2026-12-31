# OnlineOrder

A restaurant ordering application built with Java 21, Spring Boot, Spring Security, Spring Data JDBC and PostgreSQL. Spring Boot serves a bundled React client alongside the API. The repository includes the compiled web assets and their license notices.

## Run locally

Install JDK 21 and Docker Compose. Run the following commands from the repository root in PowerShell with Docker running. Use a fresh local database and a temporary password.

```powershell
$env:DATABASE_PASSWORD = [guid]::NewGuid().ToString('N')
docker compose up -d db
docker compose exec db pg_isready -U postgres -d onlineorder
```

Once PostgreSQL accepts connections, initialize the **disposable demo database** on the first launch.

```powershell
$env:INIT_DB = 'always'
.\gradlew.bat bootRun
```

Open [the local app](http://localhost:8080/) and register a test account. Stop the process with Ctrl+C and run `$env:INIT_DB = 'never'` in that shell before starting again. **The initialization script drops existing application tables and reloads sample restaurants and menus whenever initialization is enabled.** The default is `never`. Keep the same database password when reusing the Compose volume.

On Linux or macOS use `./gradlew bootRun` with the equivalent exported environment variables. The defaults connect to the onlineorder database as postgres on localhost port 5432. Override the host, port and user through `DATABASE_URL`, `DATABASE_PORT` and `DATABASE_USERNAME`.

## API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/signup`, `/login`, `/logout` | Account and session management |
| GET | `/restaurants/menu`, `/restaurant/{restaurantId}/menu` | Browse all menus or one restaurant |
| GET, POST | `/cart` | View the cart or add an item |
| POST | `/cart/checkout` | Submit the current cart |

Run `./gradlew bootJar` to package the application. The database and browser are only needed for the running demo.

## Authentication checks

The login form sends the email and password in a URL-encoded POST body. The authority lookup reads the authority column from PostgreSQL.

The Java 21 bootJar build passed. The following smoke checks ran against PostgreSQL 15.2 in a disposable Docker container, using both Microsoft Edge and HTTP requests.

| Check | Expected result |
| --- | --- |
| Register a new account with POST /signup | 201 Created |
| Sign in with a plus-addressed email and a password containing URL delimiters | 200 OK, no credentials in the URL |
| Fetch GET /cart using the session cookie | 200 OK with an empty cart, including after reload |
| Sign in with an incorrect password | 401 Unauthorized |
| Sign out with POST /logout and request the cart again | 200 OK followed by 401 Unauthorized |
