# pi-agentmd

A [pi](https://pi.dev) prompt template that scans a codebase and generates comprehensive `AGENTS.md` documentation.

## What it does

When you type `/agents` in pi, it instructs the AI to:

1. Scan your entire codebase
2. Generate structured `AGENTS.md` documentation covering architecture, entry points, commands, environment variables, conventions, and more
3. Write the file(s) to disk — creating one per package in monorepos

The output is designed to help both human contributors and AI coding agents understand, maintain, and safely modify the project.

## Installation

### Global (all projects)

```bash
pi install npm:pi-agentmd
```

### Project-local (current project only)

```bash
pi install -l npm:pi-agentmd
```

## Usage

After installing, open pi and type:

```
/agents
```

Or pass a specific path:

```
/agents /path/to/project
```

## Development

### Local testing

```bash
pi -e ./prompts
```

Or add it to your `settings.json`:

```json
{
  "packages": ["pi-agentmd"]
}
```

### Structure

```
pi-agentmd/
├── package.json          # pi package manifest
└── prompts/
    └── agents.md         # prompt template
```

## License

MIT
