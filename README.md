# Containerized Chrome for Antigravity in WSL

This repository provides a Docker-based solution for running a stable Chrome instance to support Antigravity's browser tools in WSL.

## Quick Start

1. Ensure Docker is installed and running in your WSL environment.
2. Clone this repository:
   ```bash
   git clone <repo-url>
   cd chrome-container
   ```
3. Start the container:
   ```bash
   docker compose -f docker-compose.browser.yml up -d
   ```
4. Verification:
   - Debugger UI: [http://localhost:3001](http://localhost:3001)
   - Connection Check: `curl http://localhost:3001/json/version`

## Configuration

The browser instance is provided by [browserless/chrome](https://www.browserless.io/), exposing:
- **Port 9222**: Remote debugging (Internal)
- **Port 3001**: Browserless UI and WebSocket connection

## Troubleshooting

- If port 3001 is already in use, modify the port mapping in `docker-compose.browser.yml`.
- Ensure your WSL instance has sufficient memory allocated for Chrome.
