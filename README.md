# PipraPay Integration Skill

An AI agent skill for implementing the [PipraPay](https://piprapay.com) payment gateway on any website or web app. Once installed, the agent can generate complete, production-ready integration code across multiple stacks without needing the API docs open in context.

## What This Skill Covers

- Creating a payment session and redirecting users to the PipraPay checkout
- Verifying payments server-side on the return URL
- Handling PipraPay webhooks safely and idempotently
- Processing refunds
- Security best practices (API key handling, server-side verification, idempotency)

## Supported Stacks

| Stack | Reference File |
|---|---|
| Next.js / TypeScript | `references/nextjs.md` |
| Node.js / Express | `references/nodejs.md` |
| PHP | `references/php.md` |
| Plain HTML + fetch (demo) | `references/html.md` |

## Installation

### Via skills.sh

```bash
# Install into your current workspace
skill install piprapay-integration

# Or install globally (available in all workspaces)
skill install --global piprapay-integration
```

### Manual installation

Copy the `piprapay-integration/` folder into your skills directory:

```
# Workspace-level
.agents/skills/piprapay-integration/

# Global
~/.gemini/config/skills/piprapay-integration/
```

## Trigger Phrases

This skill activates when the user mentions:

- "PipraPay", "piprapay integration", "PipraPay checkout"
- "payment gateway Bangladesh", "bKash checkout"
- "add a pay now button", "payment integration"
- Verifying, refunding, or handling webhooks for a PipraPay transaction

## File Structure

```
piprapay-integration/
├── SKILL.md              # Main skill instructions (loaded on trigger)
└── references/
    ├── nextjs.md         # Next.js / TypeScript implementation
    ├── nodejs.md         # Node.js / Express implementation
    ├── php.md            # PHP implementation
    └── html.md           # Plain HTML + fetch demo (frontend only)
```

## How It Works

The agent loads `SKILL.md` when a trigger phrase is detected, then reads only the `references/*.md` file that matches the user's stack — keeping context lean and responses accurate.
