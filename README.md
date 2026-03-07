# The Blogger MCP Server

MCP (Model Context Protocol) Server สำหรับจัดการบล็อกผ่าน AI Assistant

## Features

- 🔍 **Search Posts** - ค้นหาบทความด้วย AI
- 📝 **CRUD Operations** - สร้าง/อ่าน/แก้ไข/ลบบทความ
- 🏷️ **Tags Management** - จัดการแท็ก
- 🖼️ **AI Image Generation** - สร้างรูปภาพด้วย Gemini
- 📊 **Blog Statistics** - ดูสถิติบล็อก

## Installation

```bash
npm install
npm run build
```

## Configuration

```bash
cp .env.example .env
# แก้ไขค่า BLOG_API_URL และ BLOG_API_KEY
```

## Usage

### Development
```bash
npm run dev
```

### Production
```bash
npm start
```

## API Integration

MCP Server นี้เชื่อมต่อกับ [The Blogger API](https://github.com/yourusername/blog-api) ผ่าน REST API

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

## License

MIT
