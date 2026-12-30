# Furina

Furina is a backend API that will track Genshin Impact materials: what a character or weapon still needs, and what can be farmed today. It is written in Go and built on the [Ayaka template](https://github.com/HanashiroYuriku/ayaka), with Hexagonal Architecture.

> **Status:** in development. Accounts, email verification, login and token refresh work. The material features (daily domains, ascension calculator, inventory) are planned and not built yet, see [Known Limitations](#known-limitations).

## Technical Specifications

* **Language:** [Go](https://go.dev/) 1.25+
* **Web Framework:** [Fiber v2](https://gofiber.io/)
* **Database:** PostgreSQL with [GORM](https://gorm.io/)
* **Configuration:** Viper and godotenv (`config.yaml` with values from the environment)
* **Command Line:** Cobra
* **Security & Auth:** JWT access and refresh tokens, bcrypt
* **Validation:** go-playground/validator with rules that check the database
* **API Docs:** Swagger (swaggo)
* **Containerization:** multi-stage Docker build and Docker Compose

## Features

1. **Accounts:** registration checks the username, email and password strength, and refuses names and emails that are already used.
2. **Email verification:** a new account gets a link by email and cannot log in before it is opened. The link can be sent again after a waiting time of 5 minutes.
3. **Login:** with email or username. It returns an access token and a refresh token.
4. **Token refresh:** every refresh replaces the refresh token, so an old one stops working.
5. **Consistent errors:** one error handler gives every error the same response format, with an error per field when the input is invalid.
6. **Request ids:** every request gets an id, which is in its response and in its log lines.
7. **Health check:** `/health` reports whether the server and the database are up.
8. **Graceful shutdown:** running requests are finished before the server stops.

## Architecture

The business logic in `core` defines interfaces (ports), and the adapters around it implement them. Fiber and GORM stay outside of `core/service`.

### Dependency Direction

An arrow means "imports". Helper packages in `pkg` and the configuration are left out.

```mermaid
flowchart TD
    CMD["cmd<br>Command line"] --> BOOT["bootstrap<br>Wiring and routes"]
    BOOT --> HTTP["delivery/http<br>Handlers and DTOs"]
    BOOT --> MW["middleware<br>Auth, roles, errors"]
    BOOT --> AD["adapter<br>PostgreSQL, SMTP"]
    BOOT --> SVC

    subgraph Core["core"]
        SVC["service<br>Use cases"] --> PORT["port<br>Interfaces"]
        PORT --> ENT["entity, customerrors"]
        SVC --> ENT
    end

    HTTP --> SVC
    SVC -. uses the DTOs of .-> HTTP
    AD -. implements .-> PORT
```

### Request Flow

1. The middleware gives the request an id.
2. The handler in `internal/delivery/http` reads the JSON body and validates it.
3. The service in `internal/core/service` runs the use case through the interfaces in `internal/core/port`.
4. The repositories in `internal/adapter/repository` read and write PostgreSQL.
5. Errors come back as custom errors, and the error handler turns them into a response.

## Project Structure

```text
furina/
├── .github/workflows/ci.yml   # Tests on every push
├── cmd/                       # Command line: service (alias svc)
├── config/                    # Loads config.yaml and the environment
├── docs/                      # Generated Swagger docs
├── internal/
│   ├── adapter/               # Implements the ports
│   │   ├── database/          # PostgreSQL connection and automatic migration
│   │   ├── email/             # SMTP sender
│   │   └── repository/        # GORM repositories and transactions
│   ├── bootstrap/             # Wiring, routes, start and shutdown
│   ├── core/                  # Business logic
│   │   ├── customerrors/      # Errors of the application
│   │   ├── entity/            # User, UserVerification
│   │   ├── port/              # Interfaces the core depends on
│   │   └── service/           # Use cases
│   ├── delivery/http/         # Handlers, with request and response types in dto/
│   ├── middleware/            # Auth, roles, error handler
│   └── testingutils/          # Test fixtures and mocks
├── pkg/                       # Helpers: hash, jwt, logger, response, validator, ...
├── .env.sample                # Example environment variables
├── config.yaml                # Every setting with its default
├── Dockerfile
├── docker-compose.yml         # The app and PostgreSQL
├── TESTING.md                 # Test scenarios and results
└── main.go
```

## Getting Started

**Prerequisites:** Go 1.25 or newer and PostgreSQL, or only Docker.

```bash
git clone https://github.com/HanashiroYuriku/furina.git
cd furina
cp .env.sample .env      # then edit the values
go mod download
go run . service
```

Create the database named in `DATABASE_NAME` before the first start. The tables are created automatically.

The API runs at `http://localhost:8000`. Its health is at `http://localhost:8000/health`, and Swagger is at `http://localhost:8000/swagger/index.html`.

### Run with Docker Compose

```bash
cp .env.sample .env
docker compose up --build
```

## Configuration

| File | Purpose | What to do with it |
| --- | --- | --- |
| [.env.sample](.env.sample) | Example values for local development | Copy to `.env` and edit; never commit `.env` |
| [config.yaml](config.yaml) | Every setting, with its default as `${NAME:default}` | Read it for the advanced settings, such as log files |

| Variable | Default | Purpose |
| --- | --- | --- |
| `HTTP_PORT` | `8000` | Port of the API |
| `SERVER_PORT` | none | Port that Docker Compose publishes. Keep it equal to `HTTP_PORT` |
| `DATABASE_HOST`, `DATABASE_PORT` | `localhost`, `5432` | PostgreSQL address |
| `DATABASE_USER`, `DATABASE_PASS` | `postgres`, none | PostgreSQL account |
| `DATABASE_NAME` | `ayaka_db` | Database name |
| `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | example values | Sign the tokens. Replace both: the examples are public |
| `JWT_ACCESS_EXPIRED` | `24` | Lifetime of an access token in minutes |
| `JWT_REFRESH_EXPIRED` | `1440` | Lifetime of a refresh token in minutes |
| `FRONTEND_URL` | `http://localhost:3000` | Base URL of the frontend |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.gmail.com`, `587` | Mail server |
| `SMTP_USER`, `SMTP_PASS` | none | Mail account. The app does not start without `SMTP_USER` |

## API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/v1/auth/register` | Create an account and send the verification email |
| POST | `/api/v1/auth/resend-verification` | Send the verification email again |
| GET | `/api/v1/auth/verify` | Verify an email address with the token from the link |
| POST | `/api/v1/auth/login` | Log in with `emailUsername` and `password` |
| POST | `/api/v1/auth/refresh` | Exchange a refresh token for a new pair |
| GET | `/health` | Health of the server and database |
| GET | `/swagger/*` | API docs |

## Development

| Command | Purpose |
| --- | --- |
| `go run . service` | Start the API |
| `go build ./...` | Compile everything |
| `go test ./...` | Run all tests |
| `go vet ./...` | Look for common mistakes |
| `gofmt -w .` | Format the code |

### Adding a Feature

1. **Entity:** add the struct in `internal/core/entity/`.
2. **Port:** add the repository interface in `internal/core/port/`.
3. **Adapter:** implement it with GORM in `internal/adapter/repository/`.
4. **Service:** write the use case in `internal/core/service/`.
5. **Handler:** add the endpoint in `internal/delivery/http/`.
6. **Wiring:** connect it in `internal/bootstrap/builder.go` and `internal/bootstrap/routes.go`.

### Pre-Push Checklist

Before committing and pushing, run the verification suite locally:

```bash
# 1. Format the code
gofmt -w .

# 2. Compile and look for common mistakes
go build ./...
go vet ./...

# 3. Run all tests
go test ./...
```

## Known Limitations

* The features the project is named for are planned, not built: a daily domain tracker, an ascension calculator and an inventory with shortages.
* The code still uses the module name `be-ayaka` of the template.
* `.env.sample` sets `SERVER_PORT`, but the API reads `HTTP_PORT`.
* There is no logout, and no endpoint uses the login or role checks yet.
* The deploy job in CI cannot finish, because no step uploads the binary it downloads.

## License

[MIT](LICENSE)

## Credits & Acknowledgements

* **Hanashiro Yuriku | Dionisius Geovanni Caesario**
* **Claude Code** - *AI Pair Programmer*
  Checked this README against the code, brought it into the shared format, and fixed the broken build.
* **Yuriku & Agents** - *Personal AI team, powered by Claude*
  Tokiha (Application Maintainer): checks this README against the shared format, and its entry in the shared project list.
* Based on the [Ayaka Template](https://github.com/HanashiroYuriku/ayaka) by Hanashiro Yuriku.

**Disclaimer:** *The name Furina is inspired by a character from Genshin Impact. This project is open-source, purely for personal/educational purposes, and is not affiliated with, endorsed, or sponsored by HoYoverse/Cognosphere.*
