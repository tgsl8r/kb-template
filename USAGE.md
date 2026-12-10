# Usage

How notes are written, named, tagged, linked and organised in this vault.

## Rules

1. **Filenames**: lowercase kebab-case, no spaces: `python-asyncio-cancellation.md`.
   The human title lives in frontmatter `title:`. Clips/snapshots are prefixed
   `YYYY-MM-DD-`.
2. **Links**: standard Markdown links, paths relative to the current file:
   `[Cancellation](python-asyncio-cancellation.md)`. No `[[wikilinks]]`.
3. **Frontmatter**: YAML, block-style lists. See [Frontmatter](#frontmatter)
   for the keys and their order.
4. **Tags**: frontmatter `tags:` only, lowercase, `/` for hierarchy
   (`lang/python`). No inline `#tags`. Only tags listed in the
   [tag registry](#the-tag-registry) are allowed.
5. **Syntax**: CommonMark + GFM (tables, task lists, fenced code). Avoid
   Obsidian-only syntax (`![[embeds]]`, `%%comments%%`, Dataview). Callouts
   (`> [!note]`) are OK: they degrade to blockquotes elsewhere.

## Organising principle: a flat vault

Most notes here naturally belong to several subjects at once. A note on DMA on
an STM32 is about electronics, embedded C and a specific project. A folder
forces each note to have exactly one parent, so folders are **not** used to
organise by subject. Each organising job has one mechanism:

| Mechanism | Job                                                   |
|-----------|-------------------------------------------------------|
| Folders   | What kind of file it is (note, clip, snapshot, code)   |
| Tags      | What a note is about, in broad terms you can filter by |
| Links     | How specific notes relate to each other               |
| Hubs      | Curated, ordered starting points for a subject        |
| Metadata  | What form a note takes and how mature it is           |

The trade-off: without folders, organisation depends on following these rules
consistently. If tags drift or new notes are never linked, the vault becomes a
heap. The tag registry and regular audits exist to prevent that.

## Folders: what kind of file it is

- The top-level folders (see the README's Layout) sort files by kind, because
  each kind is handled differently. **`notes/` is flat: no subject subfolders.**
- With everything in one folder, filenames must be unique and make sense on
  their own: `python-asyncio-cancellation.md`, not `cancellation.md`. Put the
  broadest subject first so related notes sort next to each other.
- Name attachments after the note they belong to:
  `stm32-dma-timing-diagram.png`.

## Frontmatter

Keys: `title`, `created`, `type`, `status`, `tags`, `aliases`, `source`,
`snapshot`. Key order doesn't matter, and empty keys such as `aliases: []`
are fine: obsidian.nvim reorders and fills in frontmatter on save, so don't
fight it.

- `title`: the human title, in sentence case. The filename is the kebab-case
  slug of it.
- `created`: `YYYY-MM-DD`. Never change it on an existing note. If it is
  missing, use the earliest date the note itself states; if none, the file's
  modification time.
- `type`: what form the note takes, separate from what it is about. One of:
  - `note`: general notes or an explanation of a concept (the default)
  - `guide`: step-by-step instructions to reproduce something
  - `plan`: a design doc or action plan for a project
  - `reference`: a cheat sheet or lookup table
  - `snippet`: a companion note for a file in `snippets/`
  - `clip`: web content in `clips/`
  - `hub`: a curated index for a subject (see [Hubs](#hubs-curated-starting-points))
  - `log`: a dated journal or debugging log
- `status`: how mature the note is.
  - Ordinary notes: `seed` (rough), `draft`, or `evergreen` (settled).
  - Project hubs: `active`, `paused`, or `done`.
- `tags`: see [Tags](#tags-broad-categories).
- `aliases`: other names the note can be found by. Obsidian's quick switcher,
  obsidian.nvim's picker and link autocomplete all match them, and Obsidian's
  unlinked mentions search for them. A good alias is:
  - a name someone would actually type when looking for this note:
    abbreviations and their expansions (`DMA` ↔ "direct memory access"),
    alternative spellings (`C++` ↔ `cpp`), common alternative names;
  - not just a repeat of the title or filename;
  - specific enough not to match unrelated text. If an abbreviation is short
    or ambiguous, combine it with context: "STM32 DMA", not "DMA".

  Usually 0–3 per note. Too many generic aliases make search noisier.
- `source`: the original URL, for clips and notes based on one web page.
- `snapshot`: relative path to the SingleFile copy in `snapshots/`.

## Tags: broad categories

Tags say **what a note is about**, in broad terms. Each prefix is an
independent category, so a note can carry one tag from several of them:

| Prefix     | Question it answers      | Example                |
|------------|--------------------------|------------------------|
| `area/`    | Which part of my life?   | `area/work`            |
| `lang/`    | Which language?          | `lang/cpp`             |
| `tool/`    | Which tool or framework? | `tool/cmake`           |
| `topic/`   | Which concept?           | `topic/concurrency`    |
| `hw/`      | Which hardware?          | `hw/stm32`             |
| `project/` | Which personal project?  | `project/example-project` |

The `area/` tags are `area/work`, `area/projects`, `area/learning` and
`area/reference`. Every note has at least one.

The tag `inbox` marks a note that hasn't been sorted yet. Remove it once the
note has its tags, links and hub entries.

- **Two levels at most.** `topic/concurrency`, not `cs/concurrency/locks`.
  Deep tag trees turn back into folders.
- **Keep tags broad.** A tag should cover more than one or two notes. If
  something is that narrow, make it a note and link to it.
- **About 3–6 tags per note.**

### The tag registry

`tags.md` at the vault root lists every allowed tag, with a one-line
definition and any aliases (e.g. `tool/kubernetes`, alias "k8s"). A new tag is
added to the registry before it is used. Without a registry, tags drift apart
over time (`lang/c++` vs `lang/cpp`), and drift is how flat vaults fail.

## Links: how notes relate

Tags put notes into groups. Links show *how* specific notes relate.

- **Links in the prose are the strongest signal**:
  `this relies on [memory ordering](memory-ordering.md)`.
- **A `## Related` section at the end of a note** holds related notes that
  don't fit naturally in the prose. Label the relationship where it helps:
  "Prerequisite:", "Used by:", "Contrast with:".
- **Links go in the body, not in frontmatter.** Obsidian only recognises
  `[[wikilinks]]` in frontmatter, and those break the portability rule. Body
  links show up in Obsidian's backlinks pane and graph, and `rg` can find them.
- **One concept per note** is what makes linking work. Long guides and plans
  are fine as they are; pull out concepts worth reusing into their own notes.

## Hubs: curated starting points

Hubs replace folders as the way into a subject.

- A hub (`type: hub`) is a hand-written page for one subject, such as
  `embedded-hub.md` or `cpp-hub.md`. It groups and orders that subject's
  notes, with a short comment on each, so it can serve as a learning path. A
  tag can only give an unordered list.
- A note can appear in as many hubs as needed.
- Create a hub once a subject reaches about 5 notes, or as soon as you find
  yourself looking for it repeatedly.
- `index.md` links to the hubs, and the hubs link to the notes: two clicks
  from the top to anything, with no nesting.
- Each personal project gets a hub, and its notes carry the `project/<slug>`
  tag.
- External references for a subject (language docs, datasheets, specs) go in
  that subject's hub. The Bookmarks section of `index.md` is only for web
  links that apply everywhere, regardless of subject.

## Commands

Example commands for the tools listed in the README's Tooling section. Run
them from the vault root.

### Finding things

In Obsidian: search by tag (`tag:#hw/stm32`), the backlinks pane, the graph
view. From the shell:

    # Notes with a tag
    rg -l '^  - hw/stm32$' notes

    # Notes still to triage
    rg -l '^  - inbox$' notes clips

    # Notes of a given type or status
    rg -l '^type: hub$' notes
    rg -l '^status: seed$' notes

    # Search by subject, ignoring case
    rg -il 'direct memory access' notes clips

    # Inbound links to a note
    rg -F 'memory-ordering.md' -g '*.md' .

    # Open tasks across the vault
    rg -n '^\s*- \[ \]' -g '*.md' .

    # Tags in use, by frequency
    rg -IN --no-heading '^  - ' -g '*.md' notes clips | sort | uniq -c | sort -rn

    # Notes changed in the last week
    fd -e md --changed-within 7d

### Checking conventions

    # Filenames that aren't kebab-case
    fd -e md '[^a-z0-9.-]' notes

    # Stray [[wikilinks]]
    rg -n '\[\[' notes clips

    # Empty files
    fd --type empty

    # Large snapshots
    fd -S +5m . snapshots

    # Notes with no frontmatter
    fd -e md . notes -x sh -c 'head -n1 "$1" | grep -qx -- "---" || echo "$1"' _ {}

    # Notes missing a required key
    fd -e md . notes -x yq --front-matter=extract \
      'select(.title == null or .created == null or .type == null or .status == null) | filename' {}

    # Notes with no area/ tag
    fd -e md . notes -x yq --front-matter=extract \
      'select(((.tags // []) | map(select(test("^area/"))) | length) == 0) | filename' {}

    # Aliases used by more than one note
    fd -e md . notes -x yq --front-matter=extract '.aliases[]' {} | sort | uniq -d

### Reading and editing frontmatter

`yq` (mikefarah's v4) reads and edits frontmatter without touching the note
body. Give it **one file per call**: with several files, `--front-matter` only
applies to the first, and the rest are misread as whole YAML files. To query
many notes, run it per file with `fd -x`. `fd -x` runs in parallel, so sort the
output if order matters.

    # Read a key from one note
    yq --front-matter=extract '.tags' notes/<note>.md

    # Title of every note
    fd -e md . notes -x yq --front-matter=extract \
      '(filename | sub("^.*/","")) + ": " + (.title // "MISSING")' {} | sort

    # Count notes by type
    fd -e md . notes -x yq --front-matter=extract '.type' {} | sort | uniq -c

    # Notes with a given status
    fd -e md . notes -x yq --front-matter=extract 'select(.status == "seed") | filename' {}

    # Notes with a given alias
    fd -e md . notes -x yq --front-matter=extract 'select(.aliases[] == "STM32 DMA") | filename' {}

Edits use `-i` with `--front-matter=process`. Check the result with
`git diff` afterwards.

    # Set a key
    yq -i --front-matter=process '.status = "draft"' notes/<note>.md

    # Add a tag, without duplicating it
    yq -i --front-matter=process '.tags += ["area/learning"] | .tags |= unique' notes/<note>.md

    # Remove a tag
    yq -i --front-matter=process 'del(.tags[] | select(. == "inbox"))' notes/<note>.md

    # Rename a tag across every note
    fd -e md . notes -x yq -i --front-matter=process \
      '(.tags[] | select(. == "lang/c++")) = "lang/cpp"' {}

### Checking links

`lychee` exits with status 2 when it finds a broken link.

    # Broken links between files, and links to headings that don't exist
    lychee --offline --include-fragments \
      --exclude-path _templates --exclude-path snapshots --exclude-path templates .

    # External links too: slow, and contacts every site the notes link to
    lychee --include-fragments notes clips index.md

`--include-fragments` checks `#heading` links using GitHub-style anchors
(`## Tags: broad categories` → `#tags-broad-categories`). It rejects
Obsidian-style anchors such as `#Tags:%20broad%20categories`. `_templates` is
excluded because templates contain placeholder links.

### History

    # History of one note, following renames
    git log --follow -p -- notes/<note>.md

    # Word-level diff, easier to read for prose
    git diff --word-diff

    # What changed in the last week
    git log --since='1 week ago' --name-status

## Upkeep

A flat vault needs regular, mostly mechanical, upkeep:

- **Triage**: notes tagged `inbox` and new clips get tags from the registry,
  links to related notes, and a place in a hub.
- **Aliases**: when a note is written or triaged, add aliases that meet the
  definition in [Frontmatter](#frontmatter).
- **Audits**: look for
  - tags not in the registry, or used only once;
  - orphan notes with no inbound links;
  - tags with 5+ notes but no hub;
  - broken links;
  - notes stuck at `seed`;
  - aliases that are too generic, or shared by more than one note.
- **Link suggestions**: when a note is written, find existing notes it should
  link to or be linked from.
