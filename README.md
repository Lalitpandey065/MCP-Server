# Google & Database Services MCP Server

MCP (Model Context Protocol) server for Claude Desktop that provides access to Google Services (Sheets, Gmail, Calendar), PostgreSQL, and MongoDB.

## Features

- **30+ MCP Tools**:
  - **Google Sheets (4 tools)**: Read, write, append, and get sheet info
  - **Gmail (4 tools)**: List, search, get details, and send emails
  - **Google Calendar (5 tools)**: List, create, update, delete, and get event details
  - **PostgreSQL (6 tools)**: Execute queries, writes, custom SQL, list tables, and describe schemas
  - **MongoDB (11 tools)**: CRUD operations, aggregations, and database management

## Prerequisites

- Python 3.8 or higher
- Google Cloud Project with APIs enabled (Sheets, Gmail, Calendar)
- PostgreSQL database (e.g., Neon.tech)
- MongoDB cluster (e.g., MongoDB Atlas)
- OAuth 2.0 credentials (`credentials.json`)
- Claude Desktop installed

## Installation

### 1. Clone and Install Dependencies

```bash
# Navigate to project directory
cd mcppractical

# Install dependencies
pip install -r requirements.txt
```

### 2. Setup Google OAuth

1. Download `credentials.json` from [Google Cloud Console](https://console.cloud.google.com/)
2. Place `credentials.json` in the project root directory
3. Run the setup script to authenticate:

```bash
python src/setup.py
```

4. Follow the prompts to authorize access to your Google account
5. The script will create `tokens.json` with your access tokens

### 3. Configure Your Services

Edit `config.json` (use `config.example.json` as a template):

```json
{
  "google": {
    "clientId": "your-client-id",
    "clientSecret": "your-client-secret",
    "redirectUri": "http://localhost",
    "spreadsheetId": "your-spreadsheet-id",
    "calendarId": "primary"
  },
  "database": {
    "url": "postgresql://user:password@host:5432/dbname"
  },
  "mongodb": {
    "uri": "mongodb+srv://user:<password>@cluster"
  }
}
```

## Claude Desktop Setup

Add the following to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "google-services": {
      "command": "python",
      "args": ["/path/to/project/src/mcp_server.py"]
    },
    "postgresql-db": {
      "command": "python",
      "args": ["/path/to/project/src/postgres_mcp.py"]
    },
    "mongodb": {
      "command": "python",
      "args": ["/path/to/project/src/mongodb_mcp.py"]
    }
  }
}
```

## Available Tools

### Google Services
- **Sheets**: `read_sheet`, `write_sheet`, `append_sheet`, `get_sheet_info`
- **Gmail**: `list_emails`, `get_email_detail`, `send_email`, `search_emails`
- **Calendar**: `list_calendar_events`, `create_calendar_event`, `update_calendar_event`, `delete_calendar_event`, `get_calendar_event`

### Databases
- **PostgreSQL**: `execute_query`, `execute_write`, `run_custom_sql`, `list_tables`, `describe_table`, `get_table_count`
- **MongoDB**: `list_databases`, `list_collections`, `find_documents`, `insert_document`, `update_document`, `delete_document`, `aggregate`, `count_documents`, etc.

## Project Structure

```
.
├── src/
│   ├── mcp_server.py          # Main Google Services MCP
│   ├── google_auth.py         # Google OAuth handling
│   ├── google_sheets.py       # Google Sheets functions
│   ├── google_gmail.py        # Gmail functions
│   ├── google_calendar.py     # Calendar functions
│   ├── postgres_mcp.py        # PostgreSQL MCP server
│   ├── postgres_db.py         # PostgreSQL database logic
│   ├── mongodb_mcp.py         # MongoDB MCP server
│   ├── mongodb_db.py          # MongoDB database logic
│   ├── setup.py               # Initial setup script
│   └── agent.py               # Decision logic
├── config.json                # Local configuration (ignored)
├── config.example.json        # Configuration template
├── credentials.json           # Google OAuth credentials (ignored)
├── tokens.json               # OAuth tokens (ignored)
├── requirements.txt           # Python dependencies
└── README.md                  # This file
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
