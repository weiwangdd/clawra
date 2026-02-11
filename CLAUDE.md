# CLAUDE.md

## Project Overview

Clawra is an OpenClaw skill package that adds AI-powered selfie generation capabilities to OpenClaw agents. It uses xAI's Grok Imagine model (via fal.ai API) for image generation/editing, and OpenClaw Gateway API for sending images to messaging platforms (Discord, Telegram, WhatsApp, Slack, Signal, MS Teams).

## Tech Stack

- **Runtime**: Node.js >= 18.0.0
- **Languages**: JavaScript (CLI installer), TypeScript (image generation logic), Bash (shell scripts)
- **Key Dependencies** (devDependencies only):
  - `@fal-ai/client` ^1.2.0 - fal.ai API client
  - `typescript` ^5.7.0
  - `ts-node` ^10.9.2 - TypeScript runtime

## Project Structure

```
clawra/
├── bin/cli.js              # NPX installer CLI entry point (npx clawra@latest)
├── skill/
│   ├── SKILL.md            # Skill definition & documentation for OpenClaw
│   ├── assets/clawra.png   # Reference image for consistent appearance
│   └── scripts/
│       ├── clawra-selfie.sh   # Bash implementation
│       └── clawra-selfie.ts   # TypeScript implementation
├── scripts/
│   ├── clawra-selfie.sh    # Standalone bash script
│   └── clawra-selfie.ts    # Standalone TypeScript script
├── templates/
│   └── soul-injection.md   # Agent personality template
├── assets/clawra.png       # Reference image (hosted on jsDelivr CDN)
├── SKILL.md                # Top-level skill documentation
├── package.json            # NPM package metadata
└── .serena/project.yml     # Serena IDE configuration
```

## Key Commands

```bash
# Install dependencies
npm install

# Run CLI installer (interactive)
node bin/cli.js

# Run TypeScript script
npx ts-node scripts/clawra-selfie.ts "<prompt>" "<channel>" ["<caption>"]

# Run Bash script
bash scripts/clawra-selfie.sh "<prompt>" "<channel>" ["<caption>"]
```

## Required Environment Variables

- `FAL_KEY` - fal.ai API key (from https://fal.ai/dashboard/keys)
- `OPENCLAW_GATEWAY_TOKEN` - OpenClaw gateway auth token (from `openclaw doctor --generate-gateway-token`)
- `OPENCLAW_GATEWAY_URL` - Gateway URL (default: http://localhost:18789)

## Architecture Notes

- The CLI (`bin/cli.js`) is a self-contained Node.js script with no production dependencies
- Two parallel implementations exist: TypeScript (`scripts/clawra-selfie.ts`) and Bash (`scripts/clawra-selfie.sh`)
- Files under `skill/` are what gets installed to `~/.openclaw/skills/clawra-selfie/`
- Files under `scripts/` are standalone copies for direct usage
- Reference image is hosted on jsDelivr CDN: `https://cdn.jsdelivr.net/gh/SumeLabs/clawra@main/assets/clawra.png`

## Selfie Modes

- **Mirror mode** (default): Full-body/outfit shots via mirror selfie prompt
- **Direct mode**: Close-up portraits/location shots
- Auto-detection based on keywords in user request

## Code Conventions

- No production dependencies - keep the package lightweight
- CLI uses raw Node.js APIs (fs, path, readline, child_process) without frameworks
- Terminal output uses ANSI color codes for formatting
- JSON payloads use `jq` for escaping in bash scripts
- All user-facing text is currently hardcoded in English (no i18n framework)
