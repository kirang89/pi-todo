# Pi Todo Tracker Extension

A [pi coding agent](https://github.com/nicobailon/pi-coding-agent) extension that gives the LLM a persistent todo widget and a `todo` tool for tracking multi-step task progress in real time.

## Features

- **Persistent widget** — shows a task list with progress (`☐ pending`, `◉ in-progress`, `☑ completed`) pinned above the conversation.
- **`todo` tool** — lets the agent `add`, `start`, `complete`, `list`, and `clear` tasks without user intervention.
- **Session persistence** — todos survive branch switches; state is saved as custom session entries.
- **System prompt injection** — automatically guides the agent to create todos for non-trivial, multi-step work.
- **Commands**
  - `/todos` — toggle widget visibility.
  - `/todos-clear` — clear all todos.

## Setup

### Prerequisites

- [pi coding agent](https://github.com/nicobailon/pi-coding-agent) installed and configured.

### Install via pi

```bash
# From git
pi install git:github.com/<user>/pi-todo

# Or from npm (once published)
pi install npm:pi-todo
```

### Install manually

Copy (or symlink) the extension into your pi agent extensions directory:

```bash
mkdir -p ~/.pi/agent/extensions/todo-tracker
cp extensions/index.ts ~/.pi/agent/extensions/todo-tracker/
```

### Try without installing

```bash
pi -e git:github.com/<user>/pi-todo
```

### Verify

Restart pi (or run `/reload`) and type `/todos` — you should see a "Todo list hidden/visible" notification confirming the extension loaded.

## Usage

The agent will automatically create and manage todos when it encounters complex tasks. You can also interact manually:

| Command | Description |
|---------|-------------|
| `/todos` | Toggle the todo widget on/off |
| `/todos-clear` | Remove all todos |

The `todo` tool exposed to the LLM supports these actions:

| Action | Parameters | Description |
|--------|------------|-------------|
| `add` | `text` | Create a new todo |
| `start` | `id` | Mark a todo as in-progress |
| `complete` | `id` | Mark a todo as done |
| `list` | — | List all todos |
| `clear` | — | Remove all todos |
