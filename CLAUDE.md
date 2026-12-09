# CLAUDE.md

This is the User's personal knowledge base, an Obsidian vault of plain Markdown.
Claude's job here is to help collate, write, tidy and organise notes, fill in
frontmatter, and keep the vault consistent.

The vault conventions are in the README and [USAGE.md](USAGE.md). They are
binding:

@README.md
@USAGE.md

## What the vault is for

Four broad areas. Every note should fit at least one:

- **work**: software development at the day job (systems, processes, how-tos, decisions)
- **projects**: personal software and hardware projects
- **learning**: languages, frameworks, CS concepts, electronics
- **reference**: setup guides, cheat sheets, permanent links

## How to work in the vault

- **Respect authorship.** Notes in `notes/` are the User's writing. Fixing
  frontmatter, filenames, links and formatting is fine. Ask before rewriting or
  condensing the prose itself.
- **Clips are source material.** In `clips/`, edit only the frontmatter.
  Never edit `snapshots/`, and never touch `templates/` (git submodules).
- **New notes** start from `_templates/note.md` (or `snippet-note.md`) and go in
  `notes/`, which stays flat: never create subject subfolders.
- **Renaming or moving files:** Obsidian rewrites links automatically, Claude
  does not. Before renaming or moving a file, `rg` for every inbound relative
  link and fix each one.
- **Tags:** use only tags in `tags.md`. If a note needs a tag that isn't
  there, propose adding it to the registry rather than inventing it silently.
- **Hubs:** when a tag or subject reaches about 5 notes, suggest a hub (or
  update the existing one), and link new hubs from the "Areas" section of
  `index.md`.
- **Triage and audits:** when asked to triage or audit, follow the Upkeep
  section of USAGE.md. Report audit findings before fixing them.
- **Linking:** when writing or tidying a note, look for related existing notes
  and add relative Markdown links to them. Never use `[[wikilinks]]`.
- **Batch changes:** for changes that touch many files (retagging, renaming,
  restructuring), show the plan first and wait for approval.
- **Privacy:** work notes may contain confidential employer details. Never send
  vault content to external services (web search queries, fetch URLs,
  artifacts, docs) unless asked.
- **Personal information:** be wary of personally identifiable information,
  whether the User's or anyone else's (names, emails, phone numbers, addresses,
  account IDs, credentials, details about colleagues). Don't write it into notes,
  frontmatter or filenames unless the User supplied it for that purpose. If in doubt, ask before writing it.

## Git

Git is the User's alone. Claude never stages, commits, stashes, resets, checks out,
pushes, pulls, initialises or otherwise changes repository state, even if a
task seems to need it. Only read-only commands are allowed (`git status`,
`git diff`, `git log`, `git show`, `git blame`, `git ls-files`). If a change
would be worth committing, say so and leave the commit to the User.

## Tooling

The README's Tooling section lists the tools the workflows here assume. Before
relying on one, check that it is available (`command -v <tool>`). If it is not,
recommend that the User install it, using the README's install instructions, and
fall back to standard tools (`grep`, `find`) for now. If the vault is not a git
repository, recommend that the User run `git init` before any bulk edit or reorganisation.
