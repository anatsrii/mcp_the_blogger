# The Blogger MCP Server

MCP (Model Context Protocol) Server สำหรับจัดการบล็อกผ่าน AI Assistant

รองรับ: **Kimi CLI** | **Claude Desktop** | **OpenClaw**

## Features

- 🔍 **Search Posts** - ค้นหาบทความด้วย AI
- 📝 **CRUD Operations** - สร้าง/อ่าน/แก้ไข/ลบบทความ
- 🏷️ **Tags Management** - จัดการแท็ก
- 🖼️ **AI Image Generation** - สร้างรูปภาพด้วย Gemini
- 📊 **Blog Statistics** - ดูสถิติบล็อก

## Quick Start

### 1. Installation

```bash
git clone <repo-url> mcp_the_blogger
cd mcp_the_blogger
npm install
npm run build
```

### 2. Configuration

สร้างไฟล์ `.env`:

```bash
cp .env.example .env
```

แก้ไขค่า:

```env
BLOG_API_URL=https://your-blog-api.com
BLOG_API_KEY=your_api_key_here
```

### 3. Platform Setup

เลือกติดตั้งตาม platform ที่ใช้:

#### 🔷 Kimi CLI

เพิ่มใน `~/.kimi/mcp.json`:

```json
{
  "mcpServers": {
    "the-blogger": {
      "command": "node",
      "args": ["/absolute/path/to/mcp_the_blogger/dist/index.js"],
      "env": {
        "BLOG_API_URL": "https://your-blog-api.com",
        "BLOG_API_KEY": "your_api_key"
      }
    }
  }
}
```

#### 🟣 Claude Desktop

เพิ่มใน `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "the-blogger": {
      "command": "node",
      "args": ["/absolute/path/to/mcp_the_blogger/dist/index.js"],
      "env": {
        "BLOG_API_URL": "https://your-blog-api.com",
        "BLOG_API_KEY": "your_api_key"
      }
    }
  }
}
```

**Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
**macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`

#### 🟠 OpenClaw

เพิ่มใน `claw.json` หรือ project config:

```json
{
  "tools": [
    {
      "name": "the-blogger",
      "command": "node",
      "args": ["/absolute/path/to/mcp_the_blogger/dist/index.js"],
      "env": {
        "BLOG_API_URL": "https://your-blog-api.com",
        "BLOG_API_KEY": "your_api_key"
      }
    }
  ]
}
```

## Available Tools

| Tool | Description |
|------|-------------|
| `search_posts` | ค้นหาบทความด้วยคำค้น |
| `list_posts` | แสดงรายการบทความ |
| `get_post` | ดูรายละเอียดบทความ |
| `create_post` | สร้างบทความใหม่ |
| `update_post` | แก้ไขบทความ |
| `delete_post` | ลบบทความ |
| `list_tags` | แสดงรายการแท็ก |
| `get_stats` | ดูสถิติบล็อก |
| `generate_image` | สร้างรูปภาพด้วย AI |

## Usage Examples

### ค้นหาบทความ
```
ช่วยค้นหาบทความที่เกี่ยวกับ "Python"
```

### สร้างบทความ
```
สร้างบทความใหม่ชื่อ "Getting Started with MCP" 
เนื้อหาเกี่ยวกับการสร้าง MCP server
```

### สร้างรูปภาพ
```
สร้างรูปภาพสำหรับบทความ: "A futuristic robot writing a blog post"
```

## Development

```bash
# Development mode
npm run dev

# Build
npm run build

# Start
npm start
```

## Project Structure

```
mcp_the_blogger/
├── src/
│   ├── server.ts      # MCP Server entry
│   ├── tools/         # Tool handlers
│   ├── api.ts         # API client
│   └── config.ts      # Configuration
├── dist/              # Compiled output
├── SKILL.md           # Kimi CLI skill doc
├── claw.json          # OpenClaw config
├── claude.json        # Claude Desktop config
└── README.md          # This file
```

## API Integration

MCP Server นี้เชื่อมต่อกับ [The Blogger API](https://github.com/yourusername/blog-api) ผ่าน REST API

## License

```
The Blogger MCP Server
Copyright (c) 2026 Mr.Jane
Licensed under the MIT License
```

## Support

- [Kimi CLI Skills Docs](https://moonshotai.github.io/kimi-cli/en/customization/skills.html)
- [Claude Desktop Skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
- [OpenClaw Skills Docs](https://docs.openclaw.ai/tools/skills)
