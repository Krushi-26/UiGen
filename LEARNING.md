# Learning Journey: Claude Code & UIGen

## What I've Learned So Far

- How to use Claude Code as an interactive coding assistant in the terminal
- How to ask Claude to explain unfamiliar codebases (like UIGen's virtual file system and in-browser Babel pipeline)
- How to create custom slash commands to automate repetitive tasks
- How CLAUDE.md shapes Claude's behavior for a specific project
- How to control the conversation — giving clear, scoped instructions to get precise results

---

## Custom Commands I Created

### `/format`
Runs Prettier across the entire project.

**How it was built:**
1. Prettier wasn't installed — Claude installed it (`npm install --save-dev prettier`) and added a `"format"` script to `package.json`
2. Created `.claude/commands/format.md` with the content `!npm run format`
3. Now `/format` can be typed anytime to auto-format all code

**File:** `.claude/commands/format.md`
```
Run npm format to format all code in this project.

!npm run format
```

---

## Key Concepts

### CLAUDE.md
A markdown file at the project root (or `~/.claude/`) that gives Claude persistent instructions for every conversation in that project. It can define:
- Environment setup (Python path, DB credentials, API keys)
- Project architecture and file layout
- Common commands to run
- Conventions and constraints to follow

Claude reads it automatically at the start of every session — no need to re-explain the project each time.

### Custom Slash Commands
Stored in `.claude/commands/<name>.md`. When you type `/<name>`, Claude Code runs that command.
- Lines starting with `!` execute as shell commands directly
- The rest of the file is a prompt sent to Claude
- Commands are project-scoped (in `.claude/`) or global (in `~/.claude/commands/`)

### Conversation Control
Tips learned for getting better results:
- Give Claude one clear task at a time rather than bundling many things
- Ask Claude to explain before it acts on unfamiliar code
- Use `/clear` to reset context when switching to an unrelated task
- Reference specific file paths to keep Claude focused on the right code
- Ask "what does this do?" before "change this" — understanding first avoids wrong edits

---

## UIGen Project

### What It Does
An AI-powered React component generator with live preview. You describe a UI in chat, Claude generates the code, and it renders instantly in a sandboxed iframe — no build step.

### Key Architecture Insights

**Virtual File System**
All generated files live in memory (never written to disk). A React context (`FileSystemContext`) shares this state across the chat, code editor, and preview panel so they all stay in sync.

**In-Browser JSX Compilation**
Babel Standalone runs inside the browser to transpile JSX/TSX → JS on the fly. Each file is turned into a Blob URL and wired together via an ES module import map injected into a sandboxed `<iframe>`. Third-party packages are fetched live from `esm.sh`.

**AI Tool Use**
Claude is given two tools:
- `str_replace_editor` — create, edit, and insert into files
- `file_manager` — rename and delete files

Tool calls stream back to the client in real time and are applied directly to the virtual file system, which triggers the preview to re-render.

**Auth & Persistence**
JWT-based auth with SQLite via Prisma. Anonymous users can generate freely; registered users get their full project (messages + files) saved so they can resume later.

### Data Flow
```
User types prompt
  → POST /api/chat (sends current file state)
  → Claude streams tool calls
  → FileSystemContext applies file changes
  → Babel compiles files → Blob URLs
  → iframe re-renders with updated import map
```

### Tech Stack
| Layer | Tool |
|---|---|
| Framework | Next.js 15 (App Router) |
| AI | Anthropic Claude via Vercel AI SDK |
| Editor | Monaco (VS Code engine) |
| Styling | Tailwind CSS v4 |
| Database | Prisma + SQLite |
| Testing | Vitest + Testing Library |
| Formatting | Prettier |

---

## MCP Servers & Browser Automation

### What is MCP?
The **Model Context Protocol (MCP)** is a standard that lets Claude connect to external tools and services beyond its built-in capabilities. MCP servers expose tools that Claude can call — just like the built-in `str_replace_editor` tool in UIGen, but for anything: browsers, databases, APIs, file systems, etc.

### Playwright MCP
Installed and configured the **Playwright MCP server** today, which gives Claude a set of browser automation tools:
- `browser_navigate` — go to a URL
- `browser_snapshot` — capture the accessibility tree of the page (better than screenshots for understanding structure)
- `browser_take_screenshot` — capture a visual screenshot
- `browser_click`, `browser_type`, `browser_fill_form` — interact with page elements
- `browser_wait_for` — wait for text to appear or a timeout

**How it was set up:**
MCP servers are configured in Claude Code's settings. Once added, the tools become available in any conversation — Claude can call them the same way it calls any other tool.

### What We Did With It

1. **Navigated to `localhost:3000`** — used `browser_navigate` to open the UIGen app, then `browser_snapshot` + `browser_take_screenshot` to inspect the layout
2. **Described the UI** — identified the two-pane layout: left chat panel with a text input, right preview panel with Preview/Code tabs and Sign In/Sign Up buttons
3. **Attempted component generation** — typed a prompt ("Create a modern button component with primary and secondary variants, hover effects, and a loading state") into the chat input and submitted it via `browser_type` with `submit: true`

### Key Insight: Snapshot vs Screenshot
- `browser_snapshot` returns an **accessibility tree** (structured YAML of roles, labels, refs) — useful for finding elements to interact with
- `browser_take_screenshot` returns a **visual image** — useful for seeing what the page actually looks like
- For automation/interaction, always use snapshot first to get element refs, then act on them

### GitHub Integration
Claude Code has built-in GitHub awareness:
- Can read PR diffs, comments, and CI status via the `gh` CLI
- The `/review` skill triggers a code review of a PR
- The `/security-review` skill audits pending branch changes for vulnerabilities
- `gh pr create` can be called directly to open pull requests from the terminal

---

## Tips & Tricks

- Run `/format` to auto-format all code with Prettier
- The app works without an API key — it falls back to a mock provider that returns canned components
- `npm run setup` installs deps, generates the Prisma client, and runs migrations in one step
- Don't run `npm audit fix` — dependencies are pinned to specific versions that work together

---

## Next Steps to Learn

### Claude Code Features
- [ ] **Hooks** — auto-run commands on events like file saves or session end (configured in `.claude/settings.json`)
- [ ] **Memory system** — how Claude stores and recalls facts across conversations
- [ ] **MCP servers** — extending Claude with custom tools via the Model Context Protocol
- [ ] **Plan mode** — reviewing Claude's proposed changes before they're applied
- [ ] **/review and /security-review** — built-in skills for code and security review

### UIGen Codebase
- [ ] Run the test suite (`npm test`) and understand what's covered
- [ ] Trace a full request: from chat input → API route → Claude tool call → file system → preview render
- [ ] Understand how the anonymous work tracker (`anon-work-tracker.ts`) preserves work before sign-up
- [ ] Explore the Prisma schema and how projects are stored

### Broader Skills
- [ ] Write a second custom command (e.g. `/test` to run the test suite)
- [ ] Add a `.prettierrc` config to enforce project-specific formatting rules
- [ ] Try adding a new feature to UIGen with Claude's help, end-to-end
