# Customize with AI Agents

The Storefront ships with an **AI agent kit** that helps AI coding assistants turn a merchant brief into a custom
Layout, safely. It is general and design-agnostic: the visual design can change completely, while the Vue
application and its commerce behavior stay intact.

## What's in the kit

| File | Purpose |
|---|---|
| [`AGENTS.md`](https://github.com/selldone/storefront/blob/main/AGENTS.md) | Entry point that points agents to the kit |
| [`.ai-agent/AGENTS.md`](https://github.com/selldone/storefront/blob/main/.ai-agent/AGENTS.md) | Non-negotiable repository, security and release rules |
| [`.ai-agent/SKILL.md`](https://github.com/selldone/storefront/blob/main/.ai-agent/SKILL.md) | The Storefront Builder skill: the full storefront functionality contract |
| [`.ai-agent/AI_WORKFLOW.md`](https://github.com/selldone/storefront/blob/main/.ai-agent/AI_WORKFLOW.md) | End-to-end runbook for GitHub setup, build, authentication, packaging, deployment and verification |
| `.ai-agent/scripts/storefront-workflow.mjs` | Cross-platform helper for doctor, build, package, release, deploy and CDN verification |

## How it works

1. **Discovery.** The agent turns the merchant's goals, audience, brand, page requirements, content and design
   references into an implementation brief.
2. **Design planning.** It plans the visual direction on top of the existing storefront pages.
3. **Implementation.** It customizes this Vue 3/Vite app, not a new or parallel app, and keeps Selldone commerce
   contracts (products, basket, checkout, customer panel) working.
4. **Regression checks.** It verifies the result against the standard Storefront behavior.
5. **Publishing (optional).** Only when explicitly requested, it follows the guarded workflow to build, package and
   deploy the Layout, and the deployment must be independently verified.

## Ground rules

- Work in your own clone, fork or branch. Don't change the official repository's remotes.
- Don't replace the framework or create a parallel storefront app; the official Storefront is the baseline.
- Deployment is never automatic. It must be asked for and checked.
- Keep credentials out of the repository.

## Next steps

- [Project Structure](Project-Structure)
- [Deploy & Hosting](Deploy-&-Hosting)
- [Selldone CLI wiki](https://github.com/selldone/cli/wiki): the CLI also includes a packaging skill for agents.
