# PT/OS AI Compatibility Guide

Reviewed: November 29, 2026

PT/OS works with many AI assistants. Choose the edition based on how you want to keep your information. Check the tools in the AI product you actually use; capabilities vary by plan, device, region, settings and permissions.

This guide is identical in both PT/OS repositories. It is a reference for the AI and for anyone comparing platforms. You do not need to read it to get started.

## 1. Minimum Requirements

### PT/OS One

Keep one plain-text document, preferably a .txt or .md file on your own computer. Paste its contents into an AI conversation, or upload it if the AI supports that format. Ask the AI for the complete revised document when you want to update it. Save that version as your master copy.

The only requirements are that the AI can read the text, use the instructions and return the complete updated document. A file download is convenient but optional. You can use a private cloud document or another storage location if you prefer. No connector, coding tool or subscription to a particular AI service is required.

Keep the document compact enough to use with your preferred AI. The design ceilings remain 15 PDF pages, 5 MB and 20,000 tokens. These are separate limits and do not guarantee compatibility with every assistant. Prefer a much shorter document when possible. A PDF can help with upload-only interfaces, but retain an editable text master.

Start: [PT/OS One](https://github.com/cooperman411/plain-text-os-one).

### PT/OS Workspace

Workspace requires an AI that can:

1. Read files in the location you choose.
2. Create files there.
3. Update existing files there without requiring you to replace them manually.
4. Access those files in a later session.
5. Verify that its changes were saved.
6. Let you retrieve or export the files independently of the AI service.

Chat history, attached reference files and generated downloads alone do not meet these requirements. A connector that searches files may not be able to edit them. A persistent cloud computer may qualify if the user can access and export its files.

Start: [PT/OS Workspace](https://github.com/cooperman411/plain-text-os).

## 2. AI Platforms and Capabilities

The classifications apply to a specific product and storage route, rather than an entire AI company.

- **Tested (T):** The complete Workspace file test in section 6 passed in a recorded configuration.
- **Documented (D):** Official documentation describes a credible persistent read/write route. Test it in your own environment.
- **Conditional (C):** A connector, agent or other tool offers a possible route, but one or more file requirements need confirmation.
- **One (O):** Suitable for a single portable document. No qualifying Workspace route has been established for this configuration.

A user-confirmed write is useful evidence, but it is not a completed Workspace test unless the full test and configuration are recorded. One works in any of these environments if the AI can handle the entire document.

| AI product or mode | Capabilities beyond ordinary chat | Workspace route |
|---|---|---|
| ChatGPT chat with tools | Uploads, downloadable files, plugins, scheduled tasks | D: authorized GitHub or Google Docs writes; check actual tools |
| ChatGPT Work / Codex | Files, local or cloud execution, browser and app use, reusable skills | D: approved local folder or writable connected storage |
| ChatGPT Dots | Ongoing tasks, cloud computer, plugins, proactive assistance, delegation to Work/Codex | C: verify the delegated or connected storage route |
| ChatGPT Space | Persistent editable pages and folders | C: verify same-item editing, persistence and independent export |
| Claude chat | Uploads, downloadable files, connectors, Google Workspace editing | D: authorized native Google document editing |
| Claude Cowork / Code | Local file tools, connected apps, skills, scheduled Cowork tasks | D: approved local folder or writable connected storage |
| Claude Duet | Proactive assistance, background tasks, cloud browser, connected apps | C: external writable storage; Duet does not directly edit local files or existing Claude work |
| Gemini chat / Google Workspace | File generation, document editing, Google Workspace apps | D: native Google document route; verify repeat access and updates |
| Gemini Spark | Cloud tasks, schedules, skills, browser use, custom connected apps | C: verify that the selected external master can be edited |
| Google Antigravity | Local project tools, coding agents, browser and MCP | D: approved local folder |
| Grok chat | Documents, connected apps and custom connectors where available | C: verify connector write operations |
| Grok Bot | Cloud computer, persistent work, external apps, custom tools | C: verify persistent files and export or writable external storage |
| Microsoft Copilot chat | Document creation and Microsoft 365 integration where enabled | O without verified write access |
| Microsoft Copilot Cowork | Native Office document edits, skills, plugins, tasks | D: OneDrive or SharePoint |
| Mistral Vibe Chat | Ordinary chat, document tools where available | O without verified write access |
| Mistral Vibe Work | Connectors, workflows, skills, scheduled tasks | C: verify writes through the selected connector |
| Mistral Vibe Code | Local files, commands, repository operations, remote sessions | D: approved local folder or repository |
| Lumo chat / Projects | Document context, downloadable Creations | O without verified write access |
| Lumo Desktop | Local files, shell, connectors, skills, schedules | D: local file route; GitHub write user-confirmed |
| Meta Muse | Cloud agent, Mac file/app access, connectors, reminders and proactive work | C: local or connected storage; GitHub write user-confirmed |
| Perplexity chat / imported Project files | Research, uploads, connected search | O without verified write access |
| Perplexity Computer / Personal Computer / Portable Computer | Agent tasks, connectors, local folder access on supported configurations, skills and schedules | D: documented local-folder read/save route; test same-file updates |
| Hermes Agent | Local or hosted agent, file tools, memory, skills, schedules and MCP | D: persistent authorized agent folder |
| OpenClaw | Local or hosted workspace, file tools, skills and automation | D: persistent authorized agent folder |
| DeepSeek consumer chat | Ordinary chat and uploads where supported | O |
| DeepSeek Harness | Developer agent, desktop workspace, file editing and commands | D: approved local folder |
| Qwen consumer chat | Ordinary chat and uploads where supported | O |
| Qwen Code | Local project files, commands, commits and MCP | D: approved local folder |
| Brave Leo | Chat, memory, PDF attachments on supported devices | O |
| Duck.ai | Chat, images and PDF attachments for supported models | O |

An advanced AI may also work with email, calendars, customer records, browser sessions, reusable instructions (skills) and automations. These are optional PT/OS capabilities. They do not establish persistent file access by themselves. Scheduled, background and proactive work differ by product; verify that the particular action is supported and authorized.

## 3. Storage Compatibility

Plain-text files are the preferred format for Workspace as well as One. Native cloud documents are fine if the AI can maintain them and you can export your information.

The following table compares likely Workspace storage routes. D = documented write route, C = conditional route (test the required write action), U = user-confirmed GitHub write, R = read/import route only, and ? = write route not established in this review. A dash means no qualifying route was identified for that mode. These are not universal permissions.

| Product or mode | Local files | GitHub | Google Docs | Google Drive files/folders | Other storage |
|---|---|---|---|---|---|
| ChatGPT with plugins / Work / Codex | D (desktop/local) | D | D | C | Space C; other plugins C |
| Claude chat / Cowork / Code | D (Cowork/Code) | C | D | C | Other connector storage C |
| Claude Duet | - | C | C | C | Connected services C |
| Gemini / Spark / Antigravity | D (Antigravity) | C | D (Google Docs) | C | Spark cloud and connected apps C |
| Grok / Grok Bot | ? | C | C | C | Bot cloud computer C; OneDrive/SharePoint C |
| Copilot Cowork | - | C | ? | ? | OneDrive/SharePoint native Office documents D |
| Mistral Vibe Work / Code | D (Code) | D (Code repository operations) | C | C | SharePoint and other connectors C |
| Lumo Desktop | D | U | C | C | Dropbox C; Proton Drive context is not proof of write-back |
| Muse | C (Mac) | U | C | C | Cloud computer and Dropbox C |
| Perplexity Computer | D (supported local folder) | C | C | C | Connected OneDrive/SharePoint C |
| Hermes Agent / OpenClaw | D | C | C | C | Hosted agent files D if persistent and exportable |
| DeepSeek Harness / Qwen Code | D | C (Git or an authorized tool) | C (if a suitable tool is available) | C (if a suitable tool is available) | Agent workspace D if user-owned and persistent |
| Ordinary chat without write tools, including Brave Leo and Duck.ai | - | - | - | - | One: keep your own file |

Google Docs editing is separate from editing arbitrary .md or .txt files in Google Drive. A repository search connection is separate from a GitHub commit operation. Check the exact action required, rather than treating access to the service as write permission.

For GitHub, use a private personal repository, not the public starter repository. Other Git hosts such as GitLab or Bitbucket may work through authorized Git or connector tools. For Google Drive, Dropbox, OneDrive or Proton Drive, verify the actual file format and edit operation. For an agent's cloud computer, confirm that files survive the session and that you can export them. A session sandbox or a synced copy is not necessarily the master.

Perplexity's standard Google Drive search/import connection has historically been read-only for source contents. Computer may have different tools; test the actual write action rather than assuming that a Project import edits the original. See [Google Drive connector documentation](https://www.perplexity.ai/help-center/en/articles/12870620-connecting-perplexity-with-google-drive).

## 4. Connectors and Platform References

A connector gives an AI access to an external service. It might allow search, reading, editing or other actions. Only use the permissions needed for the task. The links below lead to the provider's documentation or directory. Examples are selective, not a complete inventory, and may differ between modes.

| Provider | Relevant connector examples and reference | Custom MCP |
|---|---|---|
| ChatGPT | GitHub, Google Drive/Docs, Gmail, other plugins. [Plugin guide](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) and [Google Drive setup](https://help.openai.com/en/articles/10929079-google-drive-app-and-setup-in-chatgpt). | [Supported configurations](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) |
| Claude | GitHub, Google Workspace, Slack, other connectors. [Connector guide](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) and [directory](https://claude.com/connectors). | [Remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp); desktop options differ |
| Gemini | Google Workspace apps, other connected apps. [Connected Apps](https://support.google.com/gemini/answer/13695044). | [Spark custom apps](https://support.google.com/gemini/answer/17209137); [Antigravity](https://antigravity.google/docs/learn/how-agents-work/) |
| Grok | GitHub and cloud/business services where offered. [Connector guide](https://docs.x.ai/grok/connectors); [Bot files](https://docs.x.ai/grok-bot/files-and-results). | Supported in configured Grok/Bot environments; see connector guide |
| Copilot Cowork | OneDrive, SharePoint, Microsoft 365, partner plugins such as Salesforce and Jira. [Cowork extensions](https://learn.microsoft.com/copilot/cowork/whats-new). | Custom skills and plugins documented; arbitrary MCP availability not established here |
| Mistral Vibe | GitHub, Google Drive, Gmail, Outlook, Slack, Notion, SharePoint and others. [Work connectors](https://docs.mistral.ai/vibe/work/web/connectors). | Work and [Code](https://docs.mistral.ai/vibe/code/cli/mcp-servers) |
| Lumo Desktop | Filesystem, shell, Proton Mail via Bridge, Slack, Atlassian, Dropbox, Google Drive. [Connectors](https://proton.me/support/lumo-connectors). | Local and remote MCP |
| Muse | Gmail, calendar and other services; check Settings > Connectors. [Connector guide](https://www.meta.com/en-gb/help/superintelligence/1687253048996149/). | Custom connectors documented; verify MCP transport and authentication in the actual product |
| Perplexity | GitHub, Google Drive, OneDrive, SharePoint, Gmail, Slack and others. [Computer connector overview](https://www.perplexity.ai/en-GB/hub/workshops/introducing-perplexity-computer). | [Remote connectors](https://www.perplexity.ai/changelog/what-we-shipped---march-13-2026) |
| Hermes Agent | Install only the tools or integrations needed. [Agent documentation](https://hermes-agent.nousresearch.com/). | Configured MCP tools |
| OpenClaw | Install only the tools or integrations needed. [Documentation](https://docs.openclaw.ai/). | [Configured MCP tools](https://docs.openclaw.ai/automation/cron-jobs/payloads) |
| DeepSeek Harness | File and development tools. [Tool catalog](https://github.com/DeepSeek-ai/DeepSeek-Harness/blob/master/docs/tool-catalog.md). | Check current tool configuration |
| Qwen Code | External tools and sources such as Google Drive, Slack and Figma. [Qwen Code documentation](https://qwenlm.github.io/qwen-code-docs/en/index). | [MCP setup](https://qwenlm.github.io/qwen-code-docs/en/users/features/mcp/) |
| Brave Leo / Duck.ai / ordinary chat without connectors | No qualifying external file-write route established. [Leo](https://brave.com/leo/) and [Duck.ai uploads](https://duckduckgo.com/duckduckgo-help-pages/privacy-pro/duck-ai/does-duckai-support-file-uploads). | Not established |

### Product Documentation

- ChatGPT: [Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex), [file editing in Work](https://help.openai.com/en/articles/20001278-creating-and-editing-documents-spreadsheets-and-presentations-with-chatgpt-work), [Dots](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot), [Space](https://help.openai.com/en/articles/20001549-getting-started-with-space-in-chatgpt).
- Claude: [Cowork](https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile), [Google Workspace connectors](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors), [Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet).
- Google: [Gemini file editing](https://blog.google/innovation-and-ai/products/gemini-app/edit-files-directly/), [Google Workspace document tools](https://blog.google/products-and-platforms/products/workspace/gemini-workspace-updates-march-2026/), [Spark](https://support.google.com/gemini/answer/17094507), [Antigravity](https://antigravity.google/docs/learn/how-agents-work/).
- Grok: [Bot](https://docs.x.ai/grok-bot/overview), [files and results](https://docs.x.ai/grok-bot/files-and-results).
- Microsoft: [Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork), [file operations and limitations](https://learn.microsoft.com/copilot/cowork/responsible-ai/copilot-cowork-application-card).
- Mistral: [Work, Code and Chat](https://docs.mistral.ai/vibe/choose-chat-work-code), [Vibe Code](https://docs.mistral.ai/vibe/code/overview).
- Proton: [Lumo Desktop](https://proton.me/blog/lumo-desktop-features), [Creations](https://proton.me/support/lumo-creations).
- Meta: [Muse Help Center](https://www.meta.com/en-gb/help/superintelligence/1303670544995562/), including Mac file and app access and connector permissions.
- Perplexity: [Personal Computer](https://www.perplexity.ai/personal-computer-setup), [local Project folders](https://www.perplexity.ai/changelog/ultrafast-computer-models-decisions-api-and-connector-controls).
- DeepSeek: [Harness](https://github.com/DeepSeek-ai/DeepSeek-Harness), [desktop documentation](https://github.com/DeepSeek-ai/DeepSeek-Harness/blob/master/apps/desktop/README.md).
- Brave Leo: [PDF attachments](https://brave.com/whats-new/leo-pdf-attachments/), [memory](https://brave.com/whats-new/leo-memories/).

## 5. Optional Integration Methods

Use an existing authorized connection first. If it cannot perform the required action, consider another route only if the person wants it.

| Method | When to use it |
|---|---|
| Native connector | The AI already offers a connection to the service with the required actions. |
| Third-party integration service | A native connector is missing or limited. For example, [Composio Connect](https://docs.composio.dev/docs/composio-connect) provides a remote MCP connection to many services, including GitHub, Google Docs, Google Drive and Gmail. See its [toolkit directory](https://docs.composio.dev/toolkits). |
| Custom MCP server | The AI supports the Model Context Protocol (MCP), and a compatible server exposes the required tools. For example, the [GitHub MCP server](https://github.com/github/github-mcp-server). |
| Direct API, command line or authorized browser | A capable agent has the necessary tools and permissions, and the service permits the operation. Use this when appropriate, rather than making it a setup requirement. |

MCP is a way for AI applications to use external tools. Local and remote servers, authentication methods, write tools and account restrictions differ. Support for MCP does not guarantee that every server, service or action works. Composio can be useful when the host supports its connection method and the user authorizes the relevant app. It is an optional service, not a PT/OS dependency.

Connecting another service can expose information to that service and its providers. Review permissions, privacy practices and applicable costs. Do not connect accounts, install software, enable broad filesystem access or buy a subscription without approval. Keep credentials out of PT/OS files. Recheck tool permissions and actual results before changing the master.

## 6. Compatibility Tests

### One: Read and Return

1. Give the AI a short sample of your document, preferably pasted text.
2. Ask it to identify one or two details from the sample.
3. Request a small update and the complete revised text.
4. Confirm that the change is correct and the rest of the document remains intact.
5. Save the revised master yourself, or verify an authorized direct save if you chose that method.

Repeat the check with your complete document before relying on the AI for maintenance. If the AI cannot handle it, shorten it with your approval or use another assistant to maintain it. Keep a backup and avoid overwriting a newer version.

Duck.ai currently lists PDF upload limits of 15 pages (Free), 35 pages (Plus) and 50 pages (Pro) for supported models. It does not document general Markdown or TXT file uploads. Pasting text is the simplest route. An earlier user test found that a PDF of approximately 7 MB was rejected at a 5 MB limit. Check current file-size limits independently of page limits. See [Duck.ai upload help](https://duckduckgo.com/duckduckgo-help-pages/privacy-pro/duck-ai/does-duckai-support-file-uploads).

### Workspace: Mandatory File Test

Before setup, confirm the exact location with the person. With permission:

1. Create a small test file (or an approved initial file) in that location.
2. Read it back.
3. Edit that same file.
4. Read the revised file back and confirm the change.
5. Confirm that it remains accessible in a later session and the person can retrieve or export it independently.

Remove a temporary test file only with authorization. Record the product and mode, storage route, date, observed results and any restrictions. If the test fails, explain the missing capability and stop Workspace setup. Ask before switching storage locations. Use One if persistent write access is not available.

A read-only connector, downloadable replacement, browser preview or copied document does not pass this test. If a tool reports success, verify the file contents. If moving between editions or assistants, preserve the original until the new master works and agree which copy is authoritative.

## 7. Research and Maintenance Notes

The project maintainer reports successful GitHub repository updates with Lumo and Muse as of November 29, 2026. The exact connector, account configuration and complete persistent-file test were not recorded. These are user-confirmed writes, not certification of every storage route. ChatGPT GitHub repository updates have also been observed during maintenance of these repositories.

The November 29 review uses current official product documentation for major agent and connector changes, along with prior research for other entries. The links above support the assessments; no full cross-platform account tests were conducted during this review. Treat unknown or conditional routes as such until tested.

When updating this guide, record what changed, the source and date, and the tested configuration if known. Check the write action rather than assuming all connectors are equivalent. Keep prices, model version lists, exhaustive connector inventories and installation instructions out of the guide. Update both repositories together and verify that their copies are identical.

For ordinary setup and maintenance, follow the edition's AGENT.md. Use this guide only as needed. Keep One simple; a local text file and an ordinary AI conversation are enough.
