# cloud-db-backup

A Python CLI that automates **database backups** and pushes the generated backup files (`.bak`) to **Google Drive** in the cloud.

> **Attribution:** This project was developed during my time at **Codeicus**, where it originated. The idea belongs to **Codeicus** and is published here as an open source portfolio piece under the [MIT License](https://github.com/Patricio-Montes/cloud-db-backup/blob/master/LICENSE).

## Architecture Overview

![Architecture](architecture.png)

> **Note:** This diagram was created with [draw.io](https://app.diagrams.net). The editable source is at [`docs/architecture.drawio`](https://github.com/Patricio-Montes/cloud-db-backup/blob/master/docs/architecture.drawio).

### Components

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **main.py** | Python CLI | Entry point — reads user input, orchestrates backup and upload |
| **APPConfig** | python-dotenv | Loads all configuration from `.env` environment variables |
| **ConnectionFactory** | pyodbc | Factory pattern that builds the correct DB connection per driver type |
| **GoogleApiSecurityImpl** | google-auth-oauthlib | Handles OAuth 2.0 authentication and token refresh with Google |
| **GoogleDriveImpl** | google-api-python-client | Uploads `.bak` files to Drive (simple ≤5MB, resumable >5MB) |
| **FileManagerImpl** | stdlib | Path and size helpers for the backup directory |

### Data Flow

```
User → main.py → ConnectionFactory → DB Driver → .bak file
                                                  ↓
main.py → FileManagerImpl (path validation)
main.py → GoogleDriveImpl → GoogleApiSecurityImpl (OAuth) → Google Drive API
```

### Configuration

All configuration is read from environment variables (loaded via `python-dotenv` from a local `.env` file, which is git-ignored). See [`.env.example`](https://github.com/Patricio-Montes/cloud-db-backup/blob/master/.env.example) for the full list.

## Quick Start

```bash
git clone https://github.com/Patricio-Montes/cloud-db-backup.git
cd cloud-db-backup
cp .env.example .env        # edit with your values
pip install -r requirements.txt
python main.py
```

## Related

- [Repository](https://github.com/Patricio-Montes/cloud-db-backup)
- [Issues](https://github.com/Patricio-Montes/cloud-db-backup/issues)
