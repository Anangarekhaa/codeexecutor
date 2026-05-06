# 🖥️ Secure Online Code Executor

A sandboxed code execution platform that safely runs user-submitted code in isolated Docker containers, deployed on Azure.

## What It Does
Users submit code through a React frontend → backend spins up an isolated Docker container → executes the code with resource limits → returns output safely. No code touches the host system.

## Supported Languages
- Python
- C++
- Java

## Key Features
- **Sandboxed execution** — each run isolated in its own Docker container
- **Resource limits** — CPU and memory caps prevent abuse
- **Execution timeout** — long-running or infinite loop code is killed
- **Secure output handling** — stdout/stderr captured, no shell access
- **Azure deployment** — containerized services hosted on Azure

## Tech Stack
| Layer | Technology |
|---|---|
| Frontend | React |
| Containerization | Docker |
| Cloud | Microsoft Azure |
| Execution | Per-language Docker images |

## Architecture
User submits code (React)
↓
Backend receives request
↓
Spins up isolated Docker container
↓
Executes with CPU + memory limits
↓
Captures stdout/stderr
↓
Returns output to user
↓
Container destroyed

## Run Locally
```bash
# Clone the repo
git clone https://github.com/Anangarekhaa/codeexecutor
# Install dependencies
npm install # Start the app npm start```

## Security Design - No persistent container state between runs - No access to host filesystem - Execution timeout enforced per run - Output size capped to prevent memory abuse
