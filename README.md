# PT/OS Workspace

PT/OS Workspace helps you organize your work and personal life with AI. It gives your AI a collection of files containing the information you want it to remember, including your projects, priorities, preferences and instructions for recurring work.

PT/OS stands for Plain Text Operating System. Start with a few ordinary files. Your AI helps organize and maintain them as your needs change. You decide what gets saved and where it lives.

## Start

Paste this prompt into your AI assistant.

```text
Help me set up PT/OS Workspace. Read this public repository for instructions only, ask where I want my files saved, and guide me one question at a time:
https://github.com/cooperman411/plain-text-os
```

Your AI will check its file-management tools and ask where you want to save your workspace. It will then ask questions about your life, work, interests and goals, one at a time. Once it has saved the answers you approve, it asks which area you want to work on first. You can pause at any point and resume later.

PT/OS Workspace requires an AI that can read, create and update files in storage that persists between sessions. Some configurations of ChatGPT, Claude, Microsoft Copilot, Gemini, Hermes and OpenClaw can do this. The actual tools and permissions determine whether your setup will work.

If your AI can't open the repository link, copy [AGENT.md](AGENT.md) into the conversation and ask it to follow the instructions. You can also download the repository using **Code > Download ZIP** and provide the instructions and referenced guides. Keep your personal files separate from this public repository.

## Which Edition Should You Use?

- PT/OS Workspace: A collection of files that your AI can read and maintain.
- [PT/OS One](https://github.com/cooperman411/plain-text-os-one): One portable document you can paste into an AI conversation or upload where supported. It works without file-management tools.

Choose the edition that suits the way you want to manage your information. Both can use additional AI tools where available. If your needs change, ask your AI to help you switch editions. Keep the original as a backup and decide which copy to maintain.

## What Can You Do With It?

Suppose you're running a business, looking for a job and managing several personal projects. Your workspace can hold the information your AI needs to help with each of those activities, without asking you to explain everything again.

- Projects: Background, decisions, progress and next steps.
- Priorities: Tasks, deadlines and unfinished work.
- Workflows: Instructions for activities such as weekly planning, research or email reviews.
- Reference material: Research and documents you want to use again.
- Preferences: How you want your AI to communicate, make recommendations and handle tasks.

Your AI reads the relevant files when you need help. It can update them with your approval and record the source and date of important information.

## What Does a Workspace Look Like?

Here's an example.

```text
My-PT-OS/
├── START-HERE.md
├── ABOUT-ME.md
├── CURRENT-PRIORITIES.md
├── PROJECTS/
│   ├── My-Business.md
│   └── Job-Search.md
└── WORKFLOWS/
    └── Weekly-Review.md
```

`START-HERE.md` tells your AI how to use the workspace. `ABOUT-ME.md` holds information you've chosen to save about yourself. The other files contain the details of your work. For example, the weekly review might ask your AI to check unfinished tasks and approaching deadlines, then help plan the next week.

Your AI creates files and folders when they are useful. You may eventually have dozens of files, or find that five are enough.

## Where Do the Files Live?

Choose a location you can access and back up. Your AI should use the exact location you choose. Before setup, it must create a small approved file, read it, edit it and read the revised version to verify that the save worked.

Plain text is easy to move between applications. Other formats, including Google Docs, can work if your AI has the required access. Keep an exportable copy of your information when using a service-specific format.

If your AI can't maintain files in the location you choose, it should explain why and ask before using another location. If persistent file access is unavailable, use PT/OS One.

## Using Your Workspace

Ask your AI to continue a project, review priorities or record a decision. It reads the relevant files, checks authorized sources when necessary and works within the permissions you've given it. If you want, it can track deadlines, things you're waiting on and the next steps for another assistant.

Decide how much authority your AI has to update your files. You can approve each edit, approve changes as a batch or allow routine maintenance within agreed limits. External actions require separate authorization where applicable.

If you find a useful article, GitHub repository or AI workflow, give your AI the link and ask:

```text
Review this and suggest anything useful we could add
to my PT/OS Workspace: [link]
```

Your AI should explain what would help, what tools it requires and any concerns about security, privacy or compatibility. Approve the changes before it adds them.

When you switch AI assistants, give the new one access to your workspace and its entry document. PT/OS does not automatically retrieve your previous chats or synchronize the memories of different AI services.

## Privacy and Ownership

Your personal workspace belongs in the location you choose, separate from this public repository. You control the information and which services can access it. Keep a backup, avoid storing passwords or access keys, and review the privacy practices of any online AI service that reads your files.

Your information should remain accessible even if you stop using a particular AI service.

## Where PT/OS Came From

I spent months building my own AI operating system to help manage businesses, research, projects, a job search and everyday work. Along the way, I studied agent frameworks, personal knowledge systems, AI memory projects and large language model (LLM) wikis, including Andrej Karpathy's work. I borrowed useful ideas and discarded a fair amount of unnecessary complexity.

I wanted other people to be able to build something useful through conversation with their AI, without learning to program or spending weeks configuring software.

Some ideas for managing day-to-day work came from [a-makelky's binder gist](https://gist.github.com/a-makelky/c8a4ed34b02649d62050061c3d6664eb).

## Documentation and Contributions

- [AGENT.md](AGENT.md): Instructions for creating and maintaining a workspace.
- [Capability Matrix](CAPABILITY-MATRIX.md): AI platforms, file-management capabilities and limitations.
- [Contributing](CONTRIBUTING.md): How to report problems or suggest improvements.

If something doesn't work, [open a GitHub issue](https://github.com/cooperman411/plain-text-os/issues). Explain which AI you used, what you tried and what happened. Corrections to the capability matrix are particularly useful because AI tools and permissions change frequently. Keep private information out of public issues.

## License

Unless otherwise noted, the original material in this repository is © 2026 [cooperman411](https://github.com/cooperman411) and is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE.md).

You may copy, adapt, redistribute, and use it commercially. Give appropriate credit, link to the license, and indicate if you made changes.

Your private PT/OS documents and your own original information are not automatically licensed under CC BY 4.0 merely because you used this project. If you redistribute text copied or adapted from the repository, its attribution requirements still apply.

## Other Public Projects

- [AteBit.Tech](https://github.com/cooperman411/AteBitTech)
- [AI Sales Prospecting & Outreach](https://github.com/cooperman411/ai-sales-prospecting-outreach)
- [AI Social Publishing for Muse](https://github.com/cooperman411/ai-social-publishing)
- [Hotel Group Sourcing Skill](https://github.com/cooperman411/hotel-group-rfp)
- [Hotel Revenue Management Toolkit](https://github.com/cooperman411/hotel-revenue-management)
- [Job Search Simplified](https://github.com/cooperman411/job-search-simplified)
- [PT/OS One](https://github.com/cooperman411/plain-text-os-one)
- [PT/OS Workspace](https://github.com/cooperman411/plain-text-os)
