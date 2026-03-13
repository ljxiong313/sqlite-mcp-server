# SQLite MCP 服务器

一个提供 SQLite 数据库交互工具的模型上下文协议 (MCP) 服务。该服务使 AI 助手能够通过 MCP 协议执行 SQL 查询、解释 SQL 语句、创建表和列出数据库表。

## ✨ 特性

*   **通过 AI 与数据库交互:** 使 LLM 能够通过结构化协议执行 SQLite 数据库操作。
*   **零配置启动:** 默认使用当前目录下的 `data.db`，无需复杂的数据库安装。
*   **安全的工具集:** 将读写操作分离到不同的工具中 (`read_query`, `write_query`)。
*   **模式管理:** 允许创建表 (`create_table`) 和查看表 (`list_tables`)。
*   **查询分析:** 提供分析查询执行计划的工具 (`explain_query`)。
*   **多种传输方式:** 支持 `stdio`、服务器发送事件 (`sse`) 和 `streamableHttp`。

## 🛠️ 可用工具

服务器为 MCP 客户端暴露了以下可调用的工具：

| 工具名称        | 描述                                                       | 参数                                                                 |
| --------------- | ---------------------------------------------------------- | -------------------------------------------------------------------- |
| `read_query`    | 执行 `SELECT` SQL 查询。                                   | `query` (字符串, 必需): 要执行的 `SELECT` 语句。                     |
| `write_query`   | 执行 `INSERT`、`UPDATE` 或 `DELETE` SQL 查询。             | `query` (字符串, 必需): 要执行的 `INSERT/UPDATE/DELETE` 语句。       |
| `create_table`  | 执行 `CREATE TABLE` SQL 语句。                             | `schema` (字符串, 必需): `CREATE TABLE` 语句。                       |
| `list_tables`   | 列出数据库中所有用户创建的表。                             | 无                                                                   |
| `explain_query` | 返回给定 SQL 查询的执行计划。                              | `query` (字符串, 必需): 需要解释的 SQL 查询。                        |

## 🚀 快速开始

### 环境要求

- Go 1.23 或更高版本
- (可选) GCC (如果使用 Windows，可能需要 MinGW 来编译 `go-sqlite3` CGO 部分)

### 安装

1. 克隆仓库（假设您已在对应目录）：
   ```bash
   cd sqlite-mcp-server
   ```

2. 安装依赖：
   ```bash
   go mod tidy
   ```

3. 运行服务器：
   ```bash
   go run .
   ```

## ⚙️ 配置

可以通过环境变量或 `.env` 文件配置服务器：

| 环境变量      | 描述                                                         | 默认值      |
| ------------- | ------------------------------------------------------------ | ----------- |
| `DB_PATH`     | SQLite 数据库文件的路径。                                    | `./data.db` |
| `SERVER_MODE` | 通信方式。可选值: `stdio`, `sse`, `streamableHttp`。         | `stdio`     |

示例 `.env` 文件:
```properties
DB_PATH=./my_database.db
SERVER_MODE=stdio
```

## 📖 使用指南

### 1. 在 Claude Desktop 中使用

要让 Claude Desktop 使用此 MCP 服务器，请修改您的配置文件（通常位于 `%APPDATA%\Claude\claude_desktop_config.json` 或 `~/Library/Application Support/Claude/claude_desktop_config.json`）：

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

> **注意**: 请将 `cwd` 替换为您实际的项目路径。

### 2. 工具使用示例

以下是 AI 助手如何调用这些工具的示例场景：

#### 创建表
**用户输入**: "创建一个名为 users 的表，包含 id, name, email 字段"
**工具调用**: `create_table`
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT UNIQUE
);
```

#### 插入数据
**用户输入**: "添加一个用户 Alice，邮箱是 alice@example.com"
**工具调用**: `write_query`
```sql
INSERT INTO users (name, email) VALUES ('Alice', 'alice@example.com');
```

#### 查询数据
**用户输入**: "查找所有名为 Alice 的用户"
**工具调用**: `read_query`
```sql
SELECT * FROM users WHERE name = 'Alice';
```

#### 列出表
**用户输入**: "查看数据库里有哪些表"
**工具调用**: `list_tables`
```json
{}
```

#### 解释查询
**用户输入**: "分析一下查询所有用户的执行计划"
**工具调用**: `explain_query`
```sql
SELECT * FROM users;
```

## 🔌 服务器模式说明

### `stdio` (默认)
通过标准输入/输出通信。这是 Claude Desktop 等本地客户端的标准模式。

### `sse`
启动 HTTP 服务器支持 SSE (Server-Sent Events)。
- 监听端口: `8088`
- SSE 端点: `http://localhost:8088/sse`
- 消息端点: `http://localhost:8088/message` (POST)

### `streamableHttp`
使用 Streamable HTTP 传输协议。
- 监听端口: `8088`
- 端点: `http://localhost:8088/mcp`

## 🤝 贡献

欢迎提交 Issue 和 Pull Request 来改进此项目！

## 📄 许可证

MIT License
