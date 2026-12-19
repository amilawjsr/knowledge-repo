# Knowledge Repository (`knowledge-repo`)

This repository is the canonical, version-controlled store of **atomic knowledge notes** authored automatically from GitHub activity across all repositories in your account.

## Structure

```text
notes/
├── _meta/
│   └── welcome.md
└── <repo-name>/
    └── <atomic-topic>.md
```

Each note is concise (`<= 200` lines), includes structured YAML frontmatter (`id`, `repo`, `type`, `tags`, `entities`, `relations`, `source_commits`, `source_prs`), and connects to other notes via `[[wikilinks]]`.

## Automation

- **Authoring Agent** opens Pull Requests here whenever significant commits, PRs, releases, or new repositories appear in your GitHub account.
- **Ingestion Agent** automatically embeds and indexes merged notes into your Supabase Graph+Vector Knowledge Server.
- **Nightly Reconciliation Agent** validates sync daily at `02:00 UTC`.
