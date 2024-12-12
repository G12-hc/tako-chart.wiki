# 0. System Requirements
This project is primarily built for deployment in a linux-based environment. Deployment on Windows is possible using WSL, or with additional manual steps.
- Linux-based OS
- MacOS
- Windows (Using WSL)
- Windows (Manual)

# 1. Install System Dependencies
- python3.12
- python3.12-venv
- libpq-dev
- postgresql-16 (minimum)

# 2. Clone Repository
`git clone https://github.com/G12-hc/tako-chart.git`
`cd tako-chart`

# 3. Install Python Dependencies
- Install Dependencies and Setup Virtual Environment: `make venv`
- Install Dependencies only: `make deps`

# 4. Start Webserver
`make dev-server` 