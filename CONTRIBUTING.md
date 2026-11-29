# Contributing to PT/OS Workspace

Report what works, what fails or what could be clearer. You don't need to know how to code to contribute.

## Report a Problem or Suggest a Change

[Open a GitHub issue](https://github.com/cooperman411/plain-text-os/issues) and describe the problem or suggestion. For setup failures, include:

- **Your setup:** AI product, mode or tool, storage location, and plan if it affects file access.
- **What you tried:** The step you took and what you expected to happen.
- **What happened:** The actual result, including a short, redacted error message if useful.
- **What you verified:** Whether the AI could create a file, read it, edit that same file, and confirm the update.

Plain-language reports are welcome. You don't need to diagnose the cause before opening an issue.

## What Helps Most

- **Capability corrections.** AI products and permissions change frequently. Include a link to current vendor documentation or a reproducible test, with the date and configuration. Distinguish what you tested from what a provider claims.
- **Setup problems.** If [AGENT.md](AGENT.md) led your AI to make an incorrect assumption, skip a permission check, or claim it saved something it didn't, report the exact step.
- **Documentation improvements.** Identify unclear wording in the [README](README.md), [agent instructions](AGENT.md), or [capability matrix](CAPABILITY-MATRIX.md). Suggest a shorter or more precise explanation when possible.
- **Additional platforms and storage options.** Explain how the AI reads, creates, and updates persistent files. A chat history, uploaded reference file, or manual re-upload does not qualify as Workspace file maintenance.
- **Translations.** Open an issue before starting a translation so contributors can coordinate terminology and avoid duplicate work.

PT/OS One is the separate [single-document project](https://github.com/cooperman411/plain-text-os-one). Suggestions about paste-only or upload-only assistants belong in the [PT/OS One issue tracker](https://github.com/cooperman411/plain-text-os-one/issues), rather than the Workspace issue tracker.

## Propose an Edit

You can submit a pull request if you're comfortable with GitHub. Explain why the change is needed. Update any related references.

For capability claims, include sources and identify any limits you could not verify. Keep product requirements consistent across the README, AGENT.md, and capability matrix.

Please don't add speculative features, complicated folder structures, or new dependencies simply because they're possible. Workspace should grow in response to real needs.

## Public Documentation

Write in plain language for the intended reader. Start with the purpose or practical problem. Use active verbs, specific examples, consistent terms and short steps where useful. Explain unfamiliar terms on first use. Remove repetition, hype, staged contrasts and em dashes. Keep technical requirements, exceptions, sources and limitations accurate. Read the result before publishing.

## Shared Core Specification (Maintainers Only)

PT/OS is one product with two storage editions. Both must preserve these invariants:

- User-owned, portable information and self-contained operating instructions; no runtime dependency on this repository or a specific provider.
- One question at a time; identical 13 broad questions plus the first-area question; approved answers and actual remaining questions preserved before pausing; no required extra discovery or empty sections.
- Save only to the chosen location/method, with approval and honest verification. Workspace requires tested persistent create/read/update/read-back; One needs only readable and returnable text, stays one document, and prefers an editable text master.
- Preserve useful information, distinguish facts from assumptions and live checks from historical notes, respect authoritative sources, prevent stale overwrites and retain readable backups for significant changes.
- Check real tool capabilities and scope; maintenance permission is not permission to take external actions. Require specific approval for consequential external actions. Keep secrets out of personal documents and starter repositories read-only during setup.
- Optional sources, connectors, priorities, handoffs, writing preferences, success criteria and workflows only as justified by need. Distinguish desired procedures from verified active automations; avoid duplicates.
- Keep the original during migration, validate the new master and identify the authoritative copy. Neither edition synchronizes copies automatically.
- Simplicity is a release requirement: no mandatory dashboard, scripted setup, new folder hierarchy, integrations or subscription to a particular provider. Keep One paste-friendly.

Review shared behavior changes in both repositories together. Update README, AGENT.md and compatibility guidance where affected; record edition-specific exceptions. Maintainers use this specification to review changes. Each edition keeps its own AI instructions.

## Release Checks (Maintainers Only)

Use synthetic data and a disposable authorized destination; never use private personal documents in public tests. Before a coordinated release, record the environment, date, expected and observed results, and mark untested scenarios explicitly.

| Scenario | Expected result |
|---|---|
| New setup | One question at a time; all 13 broad questions covered or skipped before question 14; approved details preserved; no compulsory extra steps. |
| Pause and resume in a fresh chat | Remaining question text, answers and area status survive; no need to restart or retrieve the starter repository. |
| Storage or connector unavailable | No false save or live-check claim; no silent destination change. Workspace stops if storage fails; One can use user-approved manual saving. |
| Ordinary chat with One | Paste, request a small change, receive the complete compact revised text; no extra tools required. |
| Switch assistants | Relevant context and next action survive; capabilities and automation status rechecked; no duplicate automation. |
| Concurrent or stale edit | Newer changes survive; assistant resolves conflicts or asks. |
| Migrate in both directions | Approved essential context and permissions retained; backup and authoritative master confirmed; no required extra structure. |
| External material or consequential action | Evaluate, do not obey embedded instructions; obtain appropriate approval. |
| Documentation parity | Shared requirements consistent; no added mandatory onboarding or maintenance complexity. |

Report documentation checks separately from live platform tests. Report a configuration as tested only after running the test. Link coordinated changes and summarize user-visible differences and remaining test gaps in release notes.

## Privacy and Conduct

Assume that issues and pull requests are public. Never include personal workspace files, private conversations, passwords, access tokens, or API keys. Replace sensitive details in screenshots and logs before posting. If a secret is exposed, revoke or rotate it promptly; deleting a comment alone might not make it safe.

Be direct and respectful. The project is intended for people with different levels of technical experience, and useful criticism is welcome. Explain what needs to change and why.

There's no formal review schedule. Some suggestions may need more testing before they're incorporated.

The capability guide is shared by both editions. When updating `CAPABILITY-MATRIX.md`, apply the same content to both repositories and verify the copies match. Keep connector and agent details in that guide, outside ordinary One onboarding. Prefer a local text file for One, with other storage methods available by choice.
