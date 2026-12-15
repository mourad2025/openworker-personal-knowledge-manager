# Personal Knowledge Manager for OpenWorker

A workspace-scoped AI coworker for searching, understanding, organizing, and maintaining a personal knowledge base with [OpenWorker](https://github.com/andrewyng/openworker).

This project packages an OpenWorker coworker definition, workspace instructions, and focused skills for common knowledge-management tasks. It is designed to help users work with their own files while keeping consequential file changes under explicit user control.

> **Project status:** Community/personal project. Review the configuration and test it in a disposable workspace before using it with important data.

## What it does

The Personal Knowledge Manager is intended to help you:

- **Search knowledge:** find relevant information across notes and documents in the selected workspace.
- **Understand documents:** summarize and explain source material while identifying the files used.
- **Organize notes:** classify information and propose suitable folders and destinations.
- **Write knowledge:** create new notes and improve drafts while distinguishing source material from AI-generated content.
- **Process an inbox:** review new files, detect possible duplicates or conflicts, and prepare one consolidated organization plan.

The project is built from native OpenWorker components rather than a separate agent framework.

## Core components

| Component | Purpose |
|---|---|
| Coworker manifest | Defines the coworker's identity, tools, skills, and default permission mode |
| `AGENTS.md` | Provides workspace-level instructions and operating rules |
| `knowledge-search` | Searches and retrieves information from the knowledge base |
| `knowledge-organizer` | Classifies notes and proposes organization changes |
| `knowledge-writer` | Creates or improves knowledge notes |
| `knowledge-digest` | Reviews inbox contents and prepares a proposed organization plan |

The digest skill should be included in a release only after verifying that its `SKILL.md` exists, is complete, and is discovered by the target OpenWorker version.

## Design principles

1. **Preserve original information.** Do not silently rewrite or replace source notes.
2. **Approval before consequential changes.** Do not move, rename, overwrite, or delete files without explicit user approval.
3. **Be transparent.** Identify the source files used to answer a question and distinguish source content from generated summaries.
4. **Handle uncertainty conservatively.** Leave ambiguous files where they are and explain the uncertainty.
5. **Respect workspace boundaries.** Operate only in the user-selected knowledge workspace, subject to the actual permissions and sandbox behavior of the installed OpenWorker version.
6. **Keep personal data out of the repository.** Publish reusable configuration—not your private knowledge base.

## Suggested workspace structure

The included workspace instructions can be used with a structure such as:

```text
Personal-Knowledge/
├── AGENTS.md
├── 01-TECHNICAL/
│   ├── Docker/
│   ├── Linux/
│   ├── SQL/
│   ├── n8n/
│   ├── Programming/
│   └── APIs/
├── 02-AI/
│   ├── OpenWorker/
│   ├── AI-Agents/
│   └── AI-Tools/
├── 03-LEARNING/
│   ├── Tutorials/
│   ├── Courses/
│   └── Projects/
├── 04-PROJECTS/
│   ├── Example-Project/
│   └── Personal-Projects/
├── 05-GENERAL-NOTES/
└── 99-INBOX/
```

Adapt the categories to your own needs. The coworker should propose structural changes rather than reorganize the knowledge base without approval.

## Repository layout

A release repository may use the following layout. Adjust it to match the actual package files and the import/discovery conventions of your OpenWorker release.

```text
personal-knowledge-manager/
├── README.md
├── MAINTAINER-GUIDE.md
├── LICENSE
├── personal-knowledge-manager/
│   └── manifest.md
├── Personal-Knowledge/
│   └── AGENTS.md
└── .coworker/
    └── skills/
        ├── knowledge-search/
        │   └── SKILL.md
        ├── knowledge-organizer/
        │   └── SKILL.md
        ├── knowledge-writer/
        │   └── SKILL.md
        └── knowledge-digest/
            └── SKILL.md
```

`Personal-Knowledge/` in the repository should contain only template instructions—not the maintainer's real notes or documents.

## Installation overview

OpenWorker's import and discovery mechanisms can change between releases. Follow the coworker/persona and project-local skill installation method documented or exposed by the OpenWorker version you have installed.

1. Clone or download this repository.
2. Review the coworker manifest, `AGENTS.md`, and every `SKILL.md`.
3. Import the coworker manifest using the supported OpenWorker coworker/persona workflow.
4. Place the skills in the selected knowledge workspace's project-local `.coworker/skills/` directory if that is the supported discovery location for your version.
5. Copy `AGENTS.md` into the root of your dedicated knowledge workspace.
6. Select that workspace in OpenWorker.
7. Test with disposable sample files before using important documents.

**Important:** Coworker manifests and skills are separate components. Copying a manifest into a skills directory does not necessarily install a coworker. Verify the supported paths and import behavior for your OpenWorker version.

See [MAINTAINER-GUIDE.md](MAINTAINER-GUIDE.md) for repository preparation, security checks, publishing, and release testing.

## Models and privacy

This project does not include or host an AI model. OpenWorker uses the model provider configured by the user.

When a cloud model provider is used, information included in model requests may be transmitted to that provider. Depending on the task and OpenWorker's request construction, this can include prompts, relevant file contents, conversation context, skill instructions, and tool results.

Files can remain stored locally while selected contents are still sent to a cloud model for reasoning. Do not assume that local storage means no data leaves the computer. Review the provider's current data-use and retention terms, avoid sending secrets or highly sensitive material, and test with non-sensitive documents first.

## Safety and limitations

- Keep backups of important files.
- Do not enable broad approval bypasses for convenience.
- Verify the actual workspace and sandbox boundaries in your OpenWorker version.
- Treat model responses, summaries, and classifications as suggestions that require review.
- Test approval behavior in a disposable workspace before granting access to valuable files.
- Never publish API keys, tokens, credentials, private notes, conversation exports, local databases, or logs.

This repository provides coworker configuration and instructions. It does not independently guarantee filesystem isolation, model accuracy, or approval enforcement; those depend on OpenWorker's implementation and configuration.

## Compatibility

Designed for [OpenWorker](https://github.com/andrewyng/openworker). It is not a standalone agent runtime and does not provide its own model, database, index, or cloud service.

OpenWorker evolves. Verify manifest fields, tool names, skill discovery, import paths, and permission behavior against the version you use. Record the version tested when publishing a release.

## Contributing

Issues and pull requests are welcome. Please:

- Keep changes focused and documented.
- Preserve the approval-first and source-preservation principles.
- Explain any new tools, dependencies, or external integrations.
- Use fictional or synthetic examples.
- Never include real user documents, credentials, private logs, or conversation data.

## License

Choose and include a license before inviting reuse. If no `LICENSE` file is included, all rights remain with the copyright holder and reuse is not automatically permitted. Check that you have the right to license every included file and retain any required third-party notices.
