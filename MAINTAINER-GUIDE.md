# Maintainer Guide

This guide covers preparing, publishing, testing, and maintaining the Personal Knowledge Manager for OpenWorker on GitHub.

## 1. Recommended repository name

**Recommended:** `openworker-personal-knowledge-manager`

Why this name:
- Identifies the OpenWorker ecosystem it is built for.
- Describes the project's purpose clearly.
- Is searchable and understandable to people browsing GitHub.
- Leaves room for future skills and improvements.

Other good options:
- `personal-knowledge-manager` — shorter and not tied as strongly to OpenWorker.
- `openworker-knowledge-coworker` — emphasizes the coworker.
- `openworker-knowledge-base-assistant` — emphasizes the knowledge-base use case.

I recommend `openworker-personal-knowledge-manager`.

Suggested GitHub description:

> A workspace-scoped OpenWorker coworker for searching, understanding, writing, and organizing a personal knowledge base.

Suggested topics:

`openworker` `ai-agent` `knowledge-management` `personal-knowledge-base` `agent-skills` `productivity`

## 2. Decide what belongs in the public repository

Publish reusable project assets only:

- Coworker manifest (`manifest.md`)
- Workspace instructions (`AGENTS.md`)
- Skills (`SKILL.md` files)
- README, license, and synthetic examples

Do not publish your actual knowledge base or local OpenWorker state.

Sensitive or private data may exist in:
- Your real `Personal-Knowledge/` workspace
- `~/.config/coworker/` (which may contain a database, conversations, inbox items, logs, settings, or credentials)
- `.env` files, API keys, provider credentials, tokens, and private configuration
- Screenshots or terminal output containing personal paths, usernames, session IDs, or secrets

Keep the public repository separate from your real knowledge workspace.

## 3. Prepare a clean staging directory

Do not initialize Git inside your real knowledge-base directory.

```bash
mkdir -p ~/github/openworker-personal-knowledge-manager
cd ~/github/openworker-personal-knowledge-manager
```

Copy only the intended distributable files into this staging directory. A possible layout is:

```text
openworker-personal-knowledge-manager/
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

Include `knowledge-digest` only if you have confirmed that the skill file exists and is complete. Do not create a placeholder that claims to provide functionality it does not contain.

The exact directory structure should be checked against the actual OpenWorker import and discovery mechanism for the version you are targeting.

## 4. Verify all package files

List the staged files, including hidden files:

```bash
find . -type f -printf '%p\n' | sort
```

Find the manifest, workspace instructions, and skills:

```bash
find . \( -name 'SKILL.md' -o -name 'manifest.md' -o -name 'AGENTS.md' \) -type f -print
```

Check that expected files are non-empty:

```bash
find . -type f -size 0 -print
```

Review the manifest and workspace instructions:

```bash
sed -n '1,240p' personal-knowledge-manager/manifest.md
sed -n '1,260p' Personal-Knowledge/AGENTS.md
```

Review all skills:

```bash
for f in .coworker/skills/*/SKILL.md; do
  [ -f "$f" ] || continue
  echo "===== $f ====="
  sed -n '1,260p' "$f"
done
```

Check YAML frontmatter and verify tool names, manifest fields, and skill-loading behavior against the OpenWorker version you actually tested.

## 5. Scan for secrets and private information

Run these checks from the staging repository root:

```bash
# List all files, including hidden files
find . -type f -printf '%p\n' | sort

# Find common secret/config filenames
find . -type f \( \
  -name '.env' -o \
  -name '*.pem' -o \
  -name '*.key' -o \
  -iname '*token*' -o \
  -iname '*credential*' \
\) -print

# Search for some common secret patterns
grep -RInE \
  'sk-[A-Za-z0-9_-]{12,}|AIza[0-9A-Za-z_-]{20,}|Bearer [A-Za-z0-9._-]{12,}|password[[:space:]]*=' \
  . --exclude-dir=.git
```

These commands are only screening aids; they cannot guarantee that a repository is clean. Manually inspect every file and remove private notes, personal details, credentials, machine-specific paths, conversation exports, databases, and logs.

## 6. Choose a license

Choose deliberately before inviting others to reuse the project.

- **MIT:** permissive, including commercial reuse, subject to its notice and attribution conditions.
- **Apache-2.0:** permissive and includes an express patent license, with additional conditions.
- **No license:** people can view a public repository, but do not automatically receive permission to reuse, modify, or redistribute its contents.

Do not license files you do not own or have permission to redistribute. Check upstream OpenWorker snippets and third-party skills for their applicable licenses and notices.

## 7. Initialize Git and inspect what will be committed

From the staging directory:

```bash
git init
git add README.md MAINTAINER-GUIDE.md personal-knowledge-manager Personal-Knowledge .coworker
```

If you have not created a `LICENSE` file yet, do not add it. Once it exists, stage it separately:

```bash
git add LICENSE
```

Inspect the staged changes:

```bash
git status --short
git diff --cached --stat
git diff --cached
```

Do not proceed until the staged content contains only files you intend to publish.

Commit:

```bash
git commit -m "Initial release of OpenWorker Personal Knowledge Manager"
```

## 8. Create the GitHub repository and push

1. Sign in to GitHub.
2. Create a repository named `openworker-personal-knowledge-manager`.
3. Choose Public or Private visibility.
4. If you already have a local README and commit, do not initialize the remote with a second README.
5. Copy the repository's HTTPS or SSH URL.

Then run, replacing the placeholder with your actual GitHub username:

```bash
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/openworker-personal-knowledge-manager.git
git push -u origin main
```

## 9. Test from a fresh clone

A successful test from your development directory is not enough. Clone the published repository into a separate temporary location:

```bash
cd ~/github
git clone https://github.com/YOUR-USERNAME/openworker-personal-knowledge-manager.git pkm-install-test
```

Use a disposable knowledge workspace with synthetic sample files. Verify:

- All expected files are present.
- The coworker manifest can be imported using the supported OpenWorker workflow.
- Project-local skills are discovered in the intended workspace.
- `AGENTS.md` is loaded as expected.
- Search and read tasks work.
- The coworker proposes organization changes before making them.
- Moving, renaming, overwriting, and deleting require the intended explicit approval.
- The coworker cannot operate outside the intended workspace, to the extent supported by the actual sandbox and permission configuration.

Do not test destructive operations on your real knowledge base.

## 10. Release checklist

Before making the repository public:

- [ ] README describes the actual implementation accurately.
- [ ] Manifest format and fields are verified against the target OpenWorker version.
- [ ] All skills have valid frontmatter and complete instructions.
- [ ] `knowledge-digest` is included only if verified.
- [ ] No private knowledge-base content is included.
- [ ] No credentials, tokens, logs, databases, or conversation exports are included.
- [ ] No unverified claims about sandbox isolation or automatic approval behavior are made.
- [ ] License and third-party notices are correct.
- [ ] Fresh-clone installation and safety tests pass.
- [ ] OpenWorker version tested is recorded in the release notes.

## 11. Maintain the project

For every release:

1. Test changes in a disposable workspace.
2. Update the README when installation, features, or compatibility changes.
3. Record the OpenWorker version tested.
4. Explain changes to tools, permissions, or file-handling behavior.
5. Review the Git diff for accidental private data.
6. Tag stable releases, for example:

```bash
git tag -a v1.0.0 -m "OpenWorker Personal Knowledge Manager v1.0.0"
git push origin v1.0.0
```

Treat preservation of user data and explicit approval for consequential changes as core project requirements—not optional conveniences.
