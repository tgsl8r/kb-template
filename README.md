# kb

Plain-Markdown knowledge base. Works as an Obsidian vault, with obsidian.nvim,
and with any shell tool (rg, fd, yq, git). The conventions that keep it that
way, and how notes are tagged, linked and organised, are in
[USAGE.md](USAGE.md).

## Layout

| Path           | Contents                                                           |
|----------------|--------------------------------------------------------------------|
| `index.md`     | Entry point; links to hubs and permanent external references       |
| `USAGE.md`     | Rules and organising strategy for notes                            |
| `tags.md`      | Tag registry: every allowed tag, with a definition                 |
| `notes/`       | Handwritten notes. Flat: no subject subfolders (see USAGE.md)      |
| `snippets/`    | Real source files (`.py`, `.sh`, `.lua`...), runnable and lintable |
| `clips/`       | Web pages converted to Markdown (Obsidian Web Clipper)             |
| `snapshots/`   | Faithful single-file HTML copies (SingleFile), stored via LFS      |
| `attachments/` | Images and other files embedded in notes                           |
| `templates/`   | Starter repos as git submodules; excluded from Obsidian search     |
| `_templates/`  | Note templates, shared by Obsidian core Templates and obsidian.nvim|
| `bin/`         | Helper scripts                                                     |

## Tooling

Recommended command-line tools. None is required to read or write notes, but
the capture and check workflows below assume they are installed.

| Tool      | What it does                                                                    |
|-----------|---------------------------------------------------------------------------------|
| `git`     | Version history for the vault; a safety net for bulk edits and reorganisations. |
| `git-lfs` | Stores the large `snapshots/` HTML files outside normal git history.            |
| `rg`      | ripgrep: fast full-text search across notes, e.g. for tags or inbound links.    |
| `fd`      | Fast, friendly `find` replacement for locating files by name.                   |
| `yq`      | Queries and edits YAML, so it can read or bulk-update note frontmatter.         |
| `lychee`  | Link checker; `--offline` mode finds broken relative links between notes.       |
| `python3` | Runs the helper scripts in `bin/`, e.g. `kb-ingest`.                            |

On Fedora:

    sudo dnf install git git-lfs ripgrep fd-find yq python3
    git lfs install           # once per user, enables the LFS filter
    cargo install lychee      # or a prebuilt binary from its GitHub releases

## Capture

- Markdown clip: Obsidian Web Clipper, template saves to `clips/`.
- Snapshot: SingleFile, filename template `kb-inbox/{page-title}.html`, then
  `bin/kb-ingest` moves it into `snapshots/` with a normalised name.

## Checks

    lychee --offline .        # broken relative links
