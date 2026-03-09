# Simple Blog Platform

A minimal blog platform built with Node.js core modules, HTML/CSS, and a Python utility script.

## Features

- Create, read, update, and delete blog posts
- Responsive design using pure CSS
- Data persistence via local JSON file
- Python utility for blog statistics

## Tech Stack

- **Backend**: Node.js (built-in modules only)
  - `http` - HTTP server
  - `fs` - File system operations
  - `url` - URL parsing
  - `path` - Path handling
- **Frontend**: HTML5, CSS3
- **Storage**: Local JSON file (posts.json)
- **Utility**: Python 3.x

## Setup & Running

### 1. Start the Blog Server
```bash
node server.js
```
The server will run on http://localhost:3000

### 2. Run Python Summary Script
```bash
python summary.py
```

## API Routes

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Display all blog posts |
| GET | `/post?id=...` | View a single post |
| GET | `/new` | Show create post form |
| POST | `/create` | Save a new post |
| GET | `/edit?id=...` | Show edit form |
| POST | `/update` | Save edited post |
| POST | `/delete` | Delete a post |

## File Structure

```
├── server.js          # Node.js backend server
├── styles.css         # CSS styling
├── posts.json         # Data storage
├── summary.py         # Python utility script
└── README.md          # This file
```

## Usage

1. Start the server with `node server.js`
2. Open http://localhost:3000 in your browser
3. Create, edit, and manage blog posts
4. Run `python summary.py` to view blog statistics

## Notes

- No npm packages or external frameworks used
- All functionality uses Node.js built-in modules only
- Data is persisted locally in posts.json
- All actions use standard HTML form submissions
