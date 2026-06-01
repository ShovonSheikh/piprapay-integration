# PipraPay Integration Skill

An AI agent skill for implementing the [PipraPay](https://piprapay.com) payment gateway on any website or web app. Once installed, the agent can generate complete, production-ready integration code across multiple stacks without needing the API docs in context.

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

Add the `piprapay/` folder to your skills library. The agent loads `SKILL.md` on trigger and reads only the relevant `references/*.md` file based on the user's stack.

## Trigger Phrases

This skill activates when the user mentions:

- "PipraPay", "piprapay integration", "PipraPay checkout"
- "payment gateway Bangladesh", "bKash checkout"
- "add a pay now button", "payment integration"
- Verifying, refunding, or webhooking a PipraPay transaction

## File Structure