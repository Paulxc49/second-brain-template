# Tools & External Integrations [OPTIONAL]

<!--
This file is for users who connect external tools to their Second Brain (calendars,
messaging, note systems, code repos, etc.).

Delete this file if you don't have any external integrations.
-->

## External Systems

{EXTERNAL_SYSTEMS}

<!--
What external systems does AI need to know exist to help you well?

Example entries:
- **Google Calendar**: primary schedule, AI can read (via MCP) but not write
- **Notion**: project notes and databases — read-only for now
- **Slack** (work): stakeholder communication, AI drafts only, never auto-sends
- **Telegram**: personal channel for approvals and quick updates
- **GitHub**: code projects, AI can read PRs and issues
- **Apple Calendar / Reminders**: personal appointments, read-only
-->

## API Integrations

{INTEGRATIONS}

<!--
APIs you've set up for AI to use. Treat these as sensitive — reference credentials
by env-var name, NEVER paste the actual key here.

Example:
- **OpenAI / Anthropic** — for general LLM calls, key in `~/.env` as `OPENAI_API_KEY`
- **MiniMax T2A** — for voice synthesis, key in `~/.env` as `MINIMAX_API_KEY`
- **HeyGen** — for digital-twin video, key in `~/.env` as `HEYGEN_API_KEY`
- **Replicate** — for image generation, key in `~/.env` as `REPLICATE_API_TOKEN`

⚠️ **Never paste actual API keys in this file.** Use placeholders and store keys
in `.env` files that are gitignored.
-->

## Consumption Policies

<!--
Which paid APIs can be called autonomously vs need preview + approval?

Example table:
| Service              | Auto-call | Preview first | Typical cost per call |
|----------------------|:---------:|:-------------:|----------------------|
| OpenAI text          | ✅        |               | ~$0.01               |
| Anthropic text       | ✅        |               | ~$0.02               |
| Image generation     |           | ✅            | ~$0.04 per image     |
| Voice / TTS          |           | ✅            | ~$0.08 per minute    |
| Video generation     |           | ✅            | ~$5 per minute       |
| External tool APIs   | varies    | varies        | varies               |

For anything above ~$1 expected spend or anything that produces a shareable output,
always preview the parameters and wait for approval before executing.
-->

## Environment Notes

<!--
Runtime / OS notes that matter for AI tasks.

Example:
- **OS**: macOS 14.x (Apple Silicon)
- **Python**: 3.12 via pyenv
- **Node**: 20.x via nvm
- **Shell**: zsh
- **Editor**: VS Code + Cursor
-->

---

## Maintenance

- **Review cadence**: Whenever you add or remove an external integration, update here.
- **Security check**: Quarterly, verify no API keys accidentally got pasted into this file or any other file in the vault.
- **Last updated**: [DATE]
