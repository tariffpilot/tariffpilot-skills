# AGENTS.md for tariffpilot-skills

- Changes MUST NOT be pushed to origin, automatically.
- Skills MUST be written in English.
- The notice that other AI models run by TariffPilot GmbH write the answer (READMEs: "How the answer is generated"; descriptions in `marketplace.json` and `plugin.json`) MUST be kept. Anthropic's directory policy requires it; never remove or shorten it away.
- Every change to a plugin's skills, README or listing MUST bump `version` in the same change, in `plugin.json` and both entries of `marketplace.json`; otherwise the marketplace submission does not see a new version.
- Skills MUST only rely on tool names and response fields the TariffPilot Manager MCP server actually exposes; check them with a read-only call before relying on them.

## Methodology

- When the user asks the AI to fix an AI-generated feature, the AI SHOULD check if the AGENTS.md needs to be updated to learn from the fix. 
- Additions MUST be as concise as possible.
