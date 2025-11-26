# DevSpace NodeJS Quickstart

## Overview
Express.js HTTP server deployed to local Kubernetes cluster using DevSpace. Demonstrates hot-reload development workflow with Node.js in Kubernetes using nodemon.

## What's Inside
- Express.js web server
- DevSpace configuration for local development
- Nodemon for automatic hot-reload on file changes
- Debug port (9229) for Node.js inspector
- Port forwarding and SSH access

## Prerequisites
- Docker
- kubectl
- DevSpace CLI
- KIND cluster running (`cvl-local`)

## Quick Start

### Using the helper script (Recommended)
```bash
./start.sh
```

### Manual setup
```bash
# Set kubeconfig to use kind cluster
export KUBECONFIG=~/.kube/config-kind-local

# Start development
devspace dev
```

## Access
- Application: http://localhost:3000
- Debug port: localhost:9229 (for Node.js debugger/inspector)

## Development Workflow
1. Run `./start.sh` to start dev mode
2. Edit `index.js`
3. Nodemon detects changes and automatically restarts the server
4. Refresh browser to see changes (no manual restart needed!)

## Features
- **Hot reload**: Nodemon watches for file changes and restarts automatically
- **Debug support**: Connects to Node.js inspector on port 9229
- **SSH access**: Connect your IDE to the remote dev environment
- **Port forwarding**: Access app and debugger from localhost
- **File sync**: Bidirectional sync between local and container

## Scripts
- `npm start` - Start with nodemon (hot-reload, debug enabled)
- `npm run start-prod` - Start without nodemon (production mode)

## Notes
- Uses separate kubeconfig (`~/.kube/config-kind-local`) to avoid conflicts with cloud clusters
- This version builds a custom image instead of using DevSpace's dev image
- `imagePullPolicy: Never` ensures local images are used
- If devspace caches wrong context, run: `rm -rf .devspace/`
