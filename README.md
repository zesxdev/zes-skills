# ZES-Skill

**Power Agent MCP Skills** — Browser automation, filesystem, REST API, database, email, OCR, PDF generation, spreadsheet manipulation, Slack integration, SSH remote execution, and system command skills for the ZES orchestration system.

## MCP Skills (Node.js)

| Skill | File | Tools | Description |
|-------|------|-------|-------------|
| CDP | `skills/cdp.js` | 11 | Chrome DevTools Protocol — navigate, screenshot, evaluate JS, extract text, click, type, console logs, performance, list tabs, accessibility, clear cache |
| Filesystem | `skills/filesystem.js` | 7 | Read, write, list, delete, exists, search (glob), mkdir |
| REST API | `skills/rest-api.js` | 2 | HTTP GET/POST with JSON parsing |
| System | `skills/system.js` | 3 | Shell exec, environment info, file stats |
| Database | `skills/database.js` | 4 | SQLite and PostgreSQL — query, execute, list tables |
| Email | `skills/email.js` | 3 | SMTP send, IMAP list/search |
| PDF Generation | `skills/pdf-gen.js` | 3 | HTML→PDF via WeasyPrint or Chrome print |
| Spreadsheet | `skills/spreadsheet.js` | 3 | CSV read/write, Excel read via node-xlsx |
| OCR | `skills/ocr.js` | 1 | Image text extraction via Tesseract CLI |
| Slack | `skills/slack.js` | 2 | Post messages, list channels |
| SSH | `skills/ssh.js` | 3 | Remote exec, SCP upload/download |

### Run the server

```bash
# Install dependencies
npm install

# Start MCP server (stdio mode)
node server.js
```

Configure in `~/.codex/config.toml`:

```toml
[mcp_servers.zes-power-agent]
command = "node"
args = ["/path/to/ZES-Skill/server.js"]
```

## Python Skills

A parallel Python implementation lives in `python/` for environments without Node.js:

| File | Description |
|------|-------------|
| `chrome_cdp.py` | Playwright-based browser automation |
| `filesystem.py` | Async file operations |
| `restapi.py` | aiohttp HTTP client |
| `database.py` | SQLite + PostgreSQL |
| `email.py` | SMTP send + IMAP |
| `system_cmds.py` | Shell execution |
| `pdf_gen.py` | WeasyPrint PDF |
| `spreadsheet.py` | CSV + Excel |
| `ocr.py` | Tesseract OCR |
| `slack.py` | Slack API |
| `ssh.py` | asyncssh remote |

```bash
pip install aiohttp aiosqlite psycopg2-binary aiosmtplib  # as needed
python -c "from python.__init__ import SkillRegistry; r = SkillRegistry(); r.dispatch('cdp', 'list_tabs')"
```

## Original Design Doc

`ZES-mcp-power-agent.md` — the original 12-skill specification document (82KB).

---

**Repository:** https://github.com/ZESCODE/ZES-Skill
**License:** MIT

## ZES Trinity

`zes-skills` is the ZES skills/MCP collection. Part of the three-agent **ZES
Trinity** with [`zesxdev/Codex-App-Zes`](https://github.com/zesxdev/Codex-App-Zes)
(executor), [`zesxdev/Hermes-Agent-Zes`](https://github.com/zesxdev/Hermes-Agent-Zes)
(orchestrator), and [`zesxdev/Claude-Code-Zes`](https://github.com/zesxdev/Claude-Code-Zes)
(reasoner/installer). The system home is [`zesxdev/zes`](https://github.com/zesxdev/zes).
See [`TRINITY.md`](TRINITY.md) / [`zes-trinity.json`](zes-trinity.json).

## Private backup

The full config + per-agent restore instructions live in the **private** sibling
repo [`zes-skills-private`](https://github.com/zesxdev/zes-skills-private) (collaborator-only, secrets excluded).
