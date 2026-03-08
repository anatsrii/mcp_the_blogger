---
name: the-blogger
description: MCP Skill สำหรับจัดการบล็อก - ค้นหา, สร้าง, แก้ไขบทความ และสร้างรูปภาพด้วย AI
metadata:
  {
    "openclaw":
      {
        "emoji": "📝",
        "requires": { "env": ["BLOG_API_URL", "BLOG_API_KEY"] },
        "primaryEnv": "BLOG_API_KEY",
      },
  }
---

# The Blogger MCP Skill

MCP (Model Context Protocol) Skill สำหรับจัดการบล็อกผ่าน AI Assistant

## Overview

Skill นี้ช่วยให้ AI สามารถ:
- ค้นหาและจัดการบทความบล็อก
- สร้างรูปภาพด้วย AI (Gemini)
- ดูสถิติและจัดการแท็ก

## Installation

### Build

```bash
cd {baseDir}
npm install
npm run build
```

### Configuration

สร้างไฟล์ `.env`:

```bash
cp {baseDir}/.env.example {baseDir}/.env
```

แก้ไขค่าใน `.env`:

```env
BLOG_API_URL=https://your-blog-api.com
BLOG_API_KEY=your_api_key_here
```

## MCP Configuration

### Kimi CLI (`~/.kimi/mcp.json`)

```json
{
  "mcpServers": {
    "the-blogger": {
      "command": "node",
      "args": ["{baseDir}/dist/server.js"],
      "env": {
        "BLOG_API_URL": "https://your-blog-api.com",
        "BLOG_API_KEY": "your_api_key"
      }
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "the-blogger": {
      "command": "node",
      "args": ["{baseDir}/dist/server.js"],
      "env": {
        "BLOG_API_URL": "https://your-blog-api.com",
        "BLOG_API_KEY": "your_api_key"
      }
    }
  }
}
```

### OpenClaw (`~/.openclaw/openclaw.json`)

```json
{
  "skills": {
    "entries": {
      "the-blogger": {
        "enabled": true,
        "env": {
          "BLOG_API_URL": "https://your-blog-api.com",
          "BLOG_API_KEY": "your_api_key"
        }
      }
    }
  }
}
```

## Available Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `search_posts` | ค้นหาบทความด้วยคำค้น | `query: string` |
| `list_posts` | แสดงรายการบทความ | `limit?: number, offset?: number` |
| `get_post` | ดูรายละเอียดบทความ | `id: string` |
| `create_post` | สร้างบทความใหม่ | `title: string, content: string, tags?: string[]` |
| `update_post` | แก้ไขบทความ | `id: string, title?: string, content?: string, tags?: string[]` |
| `delete_post` | ลบบทความ | `id: string` |
| `list_tags` | แสดงรายการแท็ก | - |
| `get_stats` | ดูสถิติบล็อก | - |
| `generate_image` | สร้างรูปภาพด้วย AI | `prompt: string, size?: string` |

## Usage Examples

### ค้นหาบทความ

```
ช่วยค้นหาบทความที่เกี่ยวกับ "Python"
```

### สร้างบทความใหม่

```
สร้างบทความใหม่ชื่อ "Getting Started with MCP" 
เนื้อหาเกี่ยวกับการสร้าง MCP server
```

### สร้างรูปภาพ

```
สร้างรูปภาพสำหรับบทความ: "A futuristic robot writing a blog post, digital art style"
```

### ดูสถิติ

```
แสดงสถิติบล็อกของฉัน
```

## Development

```bash
cd {baseDir}

# Development mode with auto-reload
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## API Integration

MCP Server นี้เชื่อมต่อกับ The Blogger API ผ่าน REST API

## License

MIT License - Copyright (c) 2026 Mr.Jane
