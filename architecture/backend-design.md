
# Backend Architecture

## Objective

Deploy and verify the first Softocare API on AWS EC2.

## Technology Stack

- Python
- FastAPI
- Uvicorn
- Python virtual environment

## Application Configuration

| Component | Configuration |
|---|---|
| Application file | main.py |
| Protocol | HTTP |
| Bind address | 127.0.0.1 |
| Port | 8000 |
| Endpoint | GET /health |

## Verification

- Uvicorn application startup successful.
- Health endpoint returned the expected JSON response.
- TCP listener verified using ss -lntp.
- Application bound to the loopback interface.

## Security Decisions

The application is restricted to local access during development.
No additional inbound security group rules were required.

## Current Limitations

- Application runs manually in the terminal.
- No automatic startup or process recovery.
- No database integration.
- No authentication.
- Health endpoint does not yet verify external dependencies.

## Status

First API successfully deployed and tested.
