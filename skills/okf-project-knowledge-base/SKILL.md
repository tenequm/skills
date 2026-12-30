---
name: okf-project-knowledge-base
description: Durable project knowledge as plain Markdown in docs/knowledge/, one fact per file with its sources. Use to record or look up a decision, finding, or rule that must outlive the session, or to fix an outdated page. Not session state.
metadata:
  version: "0.4.0"
  categories: "agents, knowledge"
  topics: "okf, knowledge-base, agent-memory, provenance, documentation"
  openclaw:
    homepage: https://github.com/tenequm/skills/tree/main/skills/okf-project-knowledge-base
    emoji: "📚"
---

# Project Knowledge Base

Facts that stay true after this session - decisions with their reasons, findings with their evidence -
live in the repository as Markdown, one per file. Plain text in a known folder, found by a direct link
or a search, does the work. Everything else here is kept small on purpose.

## Find the folder

Use the folder the repository's agent instructions name. Otherwise look for `docs/knowledge/`, then
`knowledge/`, then an `index.md` that declares `okf_version`. A subproject may have its own.

Rules in the repository win over this skill: its agent instructions, the head of the folder's
`index.md`, and any check it runs. If a check there needs more fields than this skill does, add them.

## What belongs there

A fact belongs if it will still be true next month and helps someone in a fresh clone. These do not:

- **Status:** counts, versions, work in progress, "where we left off". It stays in git or the tracker.
  A number belongs only when the number is the finding.
- **Secrets,** in private repositories too. Git history keeps them.
- **Orders to agents.** They go in `AGENTS.md`, as one line with a link to the page that has the reasons.
- **What the code already says.** Link the file instead of retelling it.

## Write a page

Search the folder first and update an existing page rather than adding a near copy. A page is:

```markdown
---
title: OAuth sign-in uses PKCE
description: Public clients cannot hold a secret, so every sign-in uses PKCE; the implicit flow is off.
sources:
  - https://datatracker.ietf.org/doc/html/rfc7636
---

Chosen because the mobile app is a public client and cannot keep a secret.
```

- **Title and description state the fact itself,** not the topic. Both are often all that gets read.
  Put in the words someone would search for, such as the error text.
- **Sources** are links, repository paths with a commit, or an honest note such as "seen in a deploy on
  2026-03-04, not reproduced". Say what was not checked. Never invent a link.
- **Keep it to one fact.** Broad pages about fast-changing systems go wrong first, because each edit
  fixes one line and nobody re-reads the rest.
- Quote a frontmatter value that contains `: ` or ` #`, or YAML misreads it.

These three fields are enough. Extra ones on existing pages are harmless: leave them. Tools that follow
the [Open Knowledge Format](https://github.com/GoogleCloudPlatform/open-knowledge-format) also need `type`.

Sort pages into `decisions/`, `findings/` and `reference/` once a flat list gets hard to scan. Start a
new folder with a real first page, never with empty scaffolding.

## Make sure it gets read

A page that nobody opens does not prevent anything. When a fact matters often, or the same trap was hit
again, put a one-line rule with a link in `AGENTS.md`, or link the page from the task's brief.

An `index.md` is optional. If there is one, prefer generating it from titles and descriptions, and never
let it block a commit. This prints the same list with no file to maintain:

```bash
rg '^(title|description):' docs/knowledge
```

## Look something up

Search with `rg`, or read the index, and open only the pages the task needs. Before you act on a page
about something that changes, check its main claim against the source it names.

## Keep it true

- **Found a page wrong? Fix or delete it now,** and re-read the whole page while you are there. Writing
  the error down somewhere else leaves the page wrong. If you may not edit, report it with the page's path.
- **Delete what stopped being true.** Git history is the archive, so no "deprecated" pages. Fix the links
  that pointed there.
- **Changed how something works?** Search the folder for it in the same task, also when the code is in
  another repository. The same claim is often on several pages.
- **After substantial work,** record what passes the test above, and say so when nothing does.
