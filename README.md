# chess-platform-deploy

Deployment setup for the online chess platform, running all components together with Docker Compose.

## Services
| Service | Role |
|---|---|
| frontend | Web interface (Nginx) and single entry point; forwards `/api`, Google sign-in and WebSocket traffic to the backend |
| backend | Spring Boot application, with a health check |
| mongodb | Users and game history |
| redis | Refresh tokens and game backups; AOF persistence and password enabled |

## Networking
- MongoDB and Redis sit on an internal network and expose no ports
- Only the frontend is reachable from outside

## Operations
- Data kept in volumes
- Services restart automatically on failure
- Container log size is capped

## Configuration
- Secrets (JWT, Google OAuth, Redis password) come from environment variables