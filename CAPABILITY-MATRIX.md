# PT/OS AI Compatibility Guide

Reviewed: November 29, 2026

## 1. Requirements

**PT/OS One:** Any AI that can read and return your complete plain-text document. Keep a .txt or .md file on your computer. No connectors or file-management tools are required.

**PT/OS Workspace:** The AI must be able to read, create and update files in persistent storage that you can access and export. Follow the file test in AGENT.md before setup. Uploaded documents and downloadable replacements alone do not qualify.

## 2. Capability Matrix

Capabilities depend on the product, account, tools and permissions. Read/write means a documented or demonstrated route, not a guarantee. Check writes where indicated. A connector that reads Google Drive files may not edit them; Google Docs editing is a separate capability.

| AI / Product | Local Files | GitHub | Google Docs / Drive | Custom MCP | Other Connectors / Reference |
|---|---|---|---|---|---|
| ChatGPT / Work / Codex / Dots | Read/write (Work, Codex) | Read/write | Docs read/write; Drive check writes | Yes | Gmail, calendar, Space; [plugins](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) |
| Claude / Cowork / Code | Read/write (Cowork, Code) | Connector or Git; check writes | Docs read/write; Drive check writes | Yes | [Connector directory](https://claude.com/connectors) |
| Claude Duet | No direct access | Check writes | Check writes | Check | [Connected apps](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) |
| Gemini / Spark / Antigravity | Read/write (Antigravity) | Git or connector; check writes | Docs read/write; Drive check writes | Spark, Antigravity | [Connected apps](https://support.google.com/gemini/answer/13695044) |
| Grok / Grok Bot | Unverified | Connector; check writes | Check writes | Yes | [Connectors](https://docs.x.ai/grok/connectors), Bot cloud files |
| Microsoft Copilot / Cowork | No direct access in Cowork | Check writes | Unverified | Unverified | OneDrive and SharePoint read/write (Office files); [Cowork](https://learn.microsoft.com/en-us/copilot/cowork) |
| Mistral Vibe Work / Code | Read/write (Code) | Read/write (Code) | Connector; check writes | Yes | [Connectors](https://docs.mistral.ai/vibe/work/web/connectors) |
| Lumo Desktop | Read/write | Write confirmed | Drive connector; check writes | Yes | Dropbox, Proton Mail; [connectors](https://proton.me/support/lumo-connectors) |
| Meta Muse | Mac access; check writes | Write confirmed | Check writes | Custom connectors; check | Dropbox, email, calendar; [connectors](https://www.meta.com/en-gb/help/superintelligence/1687253048996149/) |
| Perplexity Computer | Read/write (supported local folders) | Connector; check writes | Standard Drive connector read-only; Computer check writes | Yes | [Computer connectors](https://www.perplexity.ai/en-GB/hub/workshops/introducing-perplexity-computer) |
| Hermes Agent | Read/write | Via Git or tools | Via tools; check writes | Yes | [Agent documentation](https://hermes-agent.nousresearch.com/) |
| OpenClaw | Read/write | Via Git or tools | Via tools; check writes | Yes | [Documentation](https://docs.openclaw.ai/) |
| DeepSeek Harness | Read/write | Via Git or tools | Via tools; check writes | Check | [Harness](https://github.com/DeepSeek-ai/DeepSeek-Harness) |
| Qwen Code | Read/write | Via Git or tools | Via tools; check writes | Yes | [MCP and connectors](https://qwenlm.github.io/qwen-code-docs/en/users/features/mcp/) |
| Brave Leo | No | No known connector | No known connector | Unverified | [Leo](https://brave.com/leo/) |
| Duck.ai | No | No known connector | No known connector | Unverified | [PDF uploads](https://duckduckgo.com/duckduckgo-help-pages/privacy-pro/duck-ai/does-duckai-support-file-uploads) |

Ordinary chat modes without writing tools, including Lumo, DeepSeek and Qwen chat, are suitable for One. Dots, Duet, Space and other agent workspaces require verification of persistent storage and export. GitHub writes with ChatGPT, Lumo and Muse have been confirmed in use; full Workspace tests have not been completed for every configuration.

## 3. Optional Integrations

Use existing authorized connectors when possible. The Model Context Protocol (MCP) can give compatible assistants access to additional tools through [Composio](https://docs.composio.dev/docs/composio-connect) or a [custom MCP server](https://github.com/github/github-mcp-server). Check the actual actions, permissions and privacy terms before connecting. Neither is required for PT/OS.

Maintainers: Update both copies of this guide together. Keep entries concise and link to current provider documentation.
