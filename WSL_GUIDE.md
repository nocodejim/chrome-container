# How to Configure Antigravity to use this Container in WSL

This guide provides step-by-step instructions for configuring the Antigravity Web Browser Tool to use the containerized Chrome instance.

## Step 1: Ensure the Container is Running

Before proceeding, make sure your container is active:
```bash
cd ~/projects/chrome-container
docker compose -f docker-compose.browser.yml up -d
```

## Step 2: Configure Antigravity Browser Tool

Antigravity requires the `browser_subagent` to be aware of the remote browser.

> [!NOTE]
> Since Antigravity typically manages its own browser, using an external one in WSL requires pointing the tool to the WebSocket endpoint.

### Configuration for Antigravity

In your Antigravity settings or when prompted for browser configuration:

1. **Host**: `localhost`
2. **Port**: `3001`
3. **Endpoint**: `ws://localhost:3001`

If you are using the `open_browser_url` tool or similar, you can test it by asking Antigravity:
"Open https://google.com using the remote browser at localhost:3001"

## Step 3: Windows Integration (Optional)

If you are running Antigravity on Windows but the container is in WSL:

1. Find your WSL IP address: `hostname -I`.
2. Ensure Docker Desktop has "Expose daemon on tcp://localhost:2375 without TLS" enabled (if applicable) OR simply use the WSL IP in the connection string.
3. Use `ws://<WSL_IP>:3001` as the endpoint.

## Step 4: Verification

Check the Browserless UI at [http://localhost:3001](http://localhost:3001) to see active sessions and interactions in real-time. This is extremely helpful for debugging what Antigravity is doing!

---
*Created by Antigravity for Jim.*
