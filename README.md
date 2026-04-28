# SQLite MCP Server

A Model Context Protocol (MCP) server that provides SQLite database interaction tools. This service enables AI assistants to execute SQL queries, explain SQL statements, create tables, and list database tables through the MCP protocol.

## ✨ Features

*   **AI-Database Interaction:** Enables LLMs to perform SQLite database operations through a structured protocol.
*   **Zero-Configuration Startup:** Uses `data.db` in the current directory by default, no complex database installation required.
*   **Secure Toolset:** Separates read and write operations into different tools (`read_query`, `write_query`).
*   **Schema Management:** Allows table creation (`create_table`) and table listing (`list_tables`).
*   **Query Analysis:** Provides a tool to analyze query execution plans (`explain_query`).
*   **Multiple Transport Modes:** Supports `stdio`, Server-Sent Events (`sse`), and `streamableHttp`.

## 🛠️ Available Tools

The server exposes the following callable tools to MCP clients:

| Tool Name       | Description                                                  | Parameters                                                           |
| --------------- | ------------------------------------------------------------ | -------------------------------------------------------------------- |
| `read_query`    | Execute a `SELECT` SQL query.                                | `query` (string, required): The `SELECT` statement to execute.       |
| `write_query`   | Execute an `INSERT`, `UPDATE`, or `DELETE` SQL query.        | `query` (string, required): The `INSERT/UPDATE/DELETE` statement.    |
| `create_table`  | Execute a `CREATE TABLE` SQL statement.                      | `schema` (string, required): The `CREATE TABLE` statement.           |
| `list_tables`   | List all user-created tables in the database.                | None                                                                 |
| `explain_query` | Returns the execution plan for a given SQL query.            | `query` (string, required): The SQL query to explain.                |

## 🚀 Quick Start

### Requirements

- Go 1.23 or higher
- (Optional) GCC (MinGW may be required on Windows to compile the `go-sqlite3` CGO part)

### Installation

1. Navigate to the repository (assuming you're already in the directory):
   ```bash
   cd sqlite-mcp-server
   ```

2. Install dependencies:
   ```bash
   go mod tidy
   ```

3. Run the server:
   ```bash
   go run .
   ```

## ⚙️ Configuration

The server can be configured via environment variables or a `.env` file:

| Environment Variable | Description                                                 | Default     |
| -------------------- | ----------------------------------------------------------- | ----------- |
| `DB_PATH`            | Path to the SQLite database file.                           | `./data.db` |
| `SERVER_MODE`        | Communication mode. Options: `stdio`, `sse`, `streamableHttp`. | `stdio`     |

Example `.env` file:
```properties
DB_PATH=./my_database.db
SERVER_MODE=stdio
```

## 📖 Usage Guide

### 1. Using with Claude Desktop

To make Claude Desktop use this MCP server, modify your configuration file (typically located at `%APPDATA%\Claude\claude_desktop_config.json` or `~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "sqlite-mcp-server": {
      "command": "go",
      "args": ["run", "."],
      "cwd": "f:/ai/mcps/sqlite-mcp-server",
      "env": {
        "DB_PATH": "./data.db"
      }
    }
  }
}
```

> **Note**: Please replace `cwd` with your actual project path.

### 2. Tool Usage Examples

Here are example scenarios of how AI assistants can call these tools:

#### Create Table
**User Input**: "Create a table named users with id, name, email fields"
**Tool Call**: `create_table`
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT UNIQUE
);
```

#### Insert Data
**User Input**: "Add a user Alice with email alice@example.com"
**Tool Call**: `write_query`
```sql
INSERT INTO users (name, email) VALUES ('Alice', 'alice@example.com');
```

#### Query Data
**User Input**: "Find all users named Alice"
**Tool Call**: `read_query`
```sql
SELECT * FROM users WHERE name = 'Alice';
```

#### List Tables
**User Input**: "Show me what tables are in the database"
**Tool Call**: `list_tables`
```json
{}
```

#### Explain Query
**User Input**: "Analyze the execution plan for querying all users"
**Tool Call**: `explain_query`
```sql
SELECT * FROM users;
```

## 🔌 Server Mode Descriptions

### `stdio` (Default)
Communicates via standard input/output. This is the standard mode for local clients like Claude Desktop.

### `sse`
Starts an HTTP server with SSE (Server-Sent Events) support.
- Listening port: `8088`
- SSE endpoint: `http://localhost:8088/sse`
- Message endpoint: `http://localhost:8088/message` (POST)

### `streamableHttp`
Uses Streamable HTTP transport protocol.
- Listening port: `8088`
- Endpoint: `http://localhost:8088/mcp`

## 🤝 Contributing

Issues and Pull Requests are welcome to improve this project!

## 📄 License

MIT License
