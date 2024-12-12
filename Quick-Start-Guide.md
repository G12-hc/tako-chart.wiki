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
- cloc
- postgresql-16 (minimum)
- make (optional)

# 2. Initialise Database
### Note: If you are reading this Quick Start Guide, you should already have the SQL file to populate the database.
1. Initialise the database with `su -l postgres -c "initdb --locale=C.UTF-8 --encoding=UTF8 -D '/var/lib/postgres/data'"`
2. Start or enable the postgresql service. With systemd, `systemctl start postgresql`.
3. Create the table with `sudo -u postgres psql -c 'CREATE DATABASE hackcamp;'`
4. Populate the database with the SQL file `sudo -u postgres psql -U postgres -d hackcamp -a -f /path/to/.sql_file`

# 3. Clone Repository
Clone Directory: `git clone https://github.com/G12-hc/tako-chart.git`<br>
Navigate to repository directory: `cd tako-chart`

# 4. Install Python Dependencies
Install Dependencies and Setup Virtual Environment: `make venv`

# 5. Start Webserver
`make dev-server`

# 6. Done!
Open in browser at `https://localhost:8000`