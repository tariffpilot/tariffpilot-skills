# AGENTS.md for tariffpilot-skills

- Changes MUST NOT be pushed to origin, automatically.
- Skills MUST be written in English.
- The notice that other AI models run by TariffPilot GmbH write the answer (READMEs: "How the answer is generated"; descriptions in `marketplace.json` and `plugin.json`) MUST be kept. Anthropic's directory policy requires it; never remove or shorten it away.
- Every change to a plugin's skills, README or listing MUST bump `version` in the same change, in `plugin.json` and both entries of `marketplace.json`; otherwise the marketplace submission does not see a new version.
- Skills MUST only rely on tool names and response fields the TariffPilot Manager MCP server actually exposes; check them with a read-only call before relying on them.
- Files under `plugins/` MUST pass Anthropic's directory policy check, which matches words and word stems:
  1. No install, setup or download wording (the stem also matches `instalment`), shell commands, command-line options (`--name`), package manager names (`npm` etc.), variables (`$TOKEN`), or words like API key or credentials.
  2. No names of settings, credentials, hook or agent files (`.mcp.json`, `CLAUDE.md`, `AGENTS.md`), hook names, or Claude Code options. Configure MCP servers inline in `plugin.json`, not in a separate file.
  3. No web addresses in skills; once the plugin is live they stop an update. They may stay in the plugin README and in link fields of `plugin.json` and `marketplace.json` (`homepage`, `repository`, `url`, `privacyPolicyUrl`). The word "link" and API field names such as `url` are fine.
  4. No `${...}` placeholders, HTML character codes (`&#39;`) or links other than plain `[text](target)`.
  5. Install steps belong only in the repository README.

## Methodology

- When the user asks the AI to fix an AI-generated feature, the AI SHOULD check if the AGENTS.md needs to be updated to learn from the fix. 
- Additions MUST be as concise as possible.
