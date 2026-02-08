Containerized Chrome for Antigravity in WSL
This plan outlines how to run a Chrome instance in a Docker container to provide a stable browser environment for Antigravity's browser tools in WSL.

Proposed Changes
[NEW] 
docker-compose.browser.yml
We will create a standalone Docker Compose file to manage the browser service.

yaml
version: '3.8'
services:
  chrome:
    image: browserless/chrome:latest
    container_name: antigravity-chrome
    ports:
      - "9222:9222" # Remote debugging port
      - "3000:3000" # Browserless debugger UI
    environment:
      - MAX_CONCURRENT_SESSIONS=10
      - CONNECTION_TIMEOUT=300000
    restart: always
Verification Plan
Automated Tests
Check if the container starts correctly: docker compose -f app/docker-compose.browser.yml up -d
Verify the debugging port is accessible: curl http://localhost:9222/json/version
Manual Verification
Run the browser container using the command above.
Try to use Antigravity's browser tool (e.g., asking me to "search for x" or "open website y").
Observe if the tool can now execute browser actions without failing due to missing binaries.