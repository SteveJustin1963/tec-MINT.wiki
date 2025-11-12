### AI in the CLI: A Quick Setup Guide

Switch from browser-based AI to terminal tools for 10x faster workflows with persistent project context. This how-to covers Gemini CLI (free, Google-based), Claude Code (requires Claude Pro, $20/mo), and OpenCode (open-source, supports Grok/Claude/local models). Works on Mac/Linux/Windows (use WSL for Windows). Based on a demo workflow using shared `.md` context files for multi-AI sync.

#### Prerequisites
- Python 3+ and pip (install via `brew install python` on Mac or apt on Linux).
- Node.js/npm (via `brew install node` or apt).
- Git for versioning projects.
- Claude Pro for full Claude Code features.

#### 1. Gemini CLI (Basic AI with File/Bash Integration)
- **Install**: `pip install google-generativeai` (or `brew install gemini-cli` on Mac).
- **Setup**: Run `gemini` in a project dir (e.g., `mkdir my-project && cd my-project`). Authenticate via browser (free Gmail OK).
- **Usage**:
  1. Launch: `gemini`.
  2. Generate context: Type `/` to create `gemini.md` (auto-scans folder for instructions).
  3. Prompt: e.g., "Write a script to analyze logs in this dir" – grants file perms, executes Bash/Python.
  4. Update context: "Add research on X to gemini.md".
  5. Headless: `gemini -p "Your prompt" > output.txt`.
- **Tips**: View tools with `/tools`. Reloads context on relaunch.

#### 2. Claude Code (Agent-Based for Parallel Tasks)
- **Install**: `npm install -g @anthropic-ai/claude-code`.
- **Setup**: Run `claude` in project dir. Authenticate with Claude Pro (browser login, grant folder access).
- **Usage**:
  1. Launch: `claude`.
  2. Init context: `/init` creates `claude.md`.
  3. Create agent: `/agents` > "new" (e.g., name: "code-reviewer", model: Sonnet, tools: web/file).
  4. Prompt with agent: "@code-reviewer Review script.py for bugs" (fresh 200k-token context; runs parallel via Ctrl+O).
  5. Output style: `/output-style new` for custom personas (e.g., "Be a sarcastic debugger").
  6. Resume: `claude -r` (skip perms with `--dangerously-skip-permissions`).
- **Tips**: Tab for thinking mode; Shift+Tab for plan approval. View context: `/context`.

#### 3. OpenCode (Multi-Model Hub)
- **Install**: `npm install -g opencode`.
- **Setup**: `source ~/.bashrc` (or restart terminal). Run `opencode`. Defaults to free Grok; auth Claude via `opencode auth login`.
- **Usage**:
  1. Launch: `opencode`.
  2. Switch model: Edit `~/.opencode/config.jsonc` (add e.g., `"llama-3.2": { ... }`); use `/model llama-3.2`.
  3. Sessions: `/new` for fresh; `/timeline` to restore; `/share` for URL export.
  4. Prompt: Auto-loads project context; e.g., "Generate README from these files".
  5. Local/offline: Download models via Ollama integration (`llama list`).
- **Tips**: Headless server: `opencode server`; attach with client.

#### Multi-AI Workflow: Sync & Version
1. In shared project dir, launch all: `gemini`, `claude`, `opencode` (each loads its `.md`).
2. Cross-prompt: e.g., In Claude: "@agent Use Gemini headless: gemini -p 'Research Y'".
3. Sync contexts: Manually copy updates between `*.md` files or use a closing prompt: "Summarize session and update all .md files".
4. Version: `git add . && git commit -m "AI session: Added Z"`. Resume: Ask "Where are we?" on relaunch.

#### Pro Tips
- **Security**: Always review file/web perms; use Git for backups.
- **Scale**: Tie to Obsidian/Git for notes; run in tmux for multi-pane.
- **Resources**: Full commands at [GitHub repo](https://github.com/theNetworkChuck/ai-in-the-terminal).

This setup turns your terminal into an AI powerhouse—start with Gemini for free testing.