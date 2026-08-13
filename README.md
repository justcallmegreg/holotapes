# holotapes

A holotape is a plan made portable: a self-contained YAML file carrying a plan graph plus all it needs to run - the roles its nodes use, those roles' skills, and the cast of agents to crew it. Import it into any KAIN project and the graph, roles and skills are rebuilt; the cast materializes when the plan starts. Always a template, never a snapshot.

This repository is a **shelf** — a curated collection of holotapes that any KAIN
install can register as a Library and import from.

## Layout

```
books/                    the holotapes themselves, one YAML per tape
.github/
  workflows/              CI
  ISSUE_TEMPLATE/         issue forms
LICENSE.txt               Apache License 2.0
README.md
VERSION.txt               semantic version of this shelf
```

`books/` is the directory name KAIN's operator looks in by default. It can be
overridden per-Library with the `path` field, but keeping the default means a
shelf registers with nothing but its repository URL.

## Using this shelf

Register it once, from the console's **Library** page or as a `Library` resource:

```yaml
apiVersion: kain.gatecastle.net/v1alpha1
kind: Library          # cluster-scoped
metadata:
  name: holotapes
spec:
  repo: https://github.com/justcallmegreg/holotapes
  ref: main            # defaults to main
  path: books          # defaults to books
```

The operator fetches the repository, indexes every valid tape under `books/`,
and caches the result. Tapes then appear in the Planner's **+ Holotape** picker
under the **Library** tab, fuzzy-searchable by name, title and description
across every registered shelf. Picking one runs the same import pipeline as an
uploaded or pasted file — which is why a good `title` and `description` on each
tape is what makes a shelf usable.

The repository must be a **public `https://github.com/...` URL** — the fetcher
downloads a tarball anonymously and has no credential path, and no other host
is accepted.

## What a holotape contains

Five sections, all resolved by name at import time:

| Section    | What it carries                                                         |
|------------|-------------------------------------------------------------------------|
| `metadata` | slug, title, description, author, version                                |
| `plan`     | the graph — containers, nodes, edges, cedges                             |
| `roles`    | every role any node references (model, base prompt, shell access, skills)|
| `skills`   | every skill those roles reference, as git repo/ref/path                  |
| `agents`   | the cast — the crew that will run the plan                               |

Live `status` and `run` never appear in a tape. A holotape is a template, so it
always imports as `pending` / `idle`, and node positions are relative to the
tape's own origin so it can be dropped anywhere on a canvas.

Importing a tape does **not** create agents. The cast is recorded against the
target project and the real agents are materialized when the plan is started,
skipping any name already present.

## Adding a holotape

Drop a `.yaml` (or `.yml`) file in `books/`. The filename is yours to choose —
tapes are identified by `metadata.name`, not by path — but matching the two
keeps the shelf easy to read. Nested subdirectories under `books/` are indexed
too, so grouping by theme is fine.

Every tape must have:

- `kind: Holotape` — `kind: Book` is still accepted for tapes exported before
  the rename, but new tapes should use `Holotape`
- a non-empty `metadata.name`, a DNS-1123 slug (lowercase alphanumerics and
  hyphens, starting and ending alphanumeric)
- referential integrity: every `node.role` present in `roles`, every skill a
  role names present in `skills`, and every container and edge endpoint
  resolving inside the tape

Two size limits apply, both enforced at fetch time: **256 KiB per tape file**
and **8 MiB for the repository archive** as a whole.

A tape that fails the operator's checks is **skipped silently** rather than
failing the sync, so a broken file costs you a missing tape and no error. The
deeper structural checks — graph invariants, no cycles, cross-references —
run at import time in the console, which does report the reason. Validate a
tape by importing it before relying on it.

## Versioning

`VERSION.txt` holds the semantic version of the shelf as a whole, and moves on
its own schedule:

- **patch** — a fix to an existing tape that does not change what it does
- **minor** — a new tape, or new capability in an existing one
- **major** — a tape removed or renamed, or a change that breaks an existing
  import

Each tape also carries its own `metadata.version` integer, independent of the
shelf version.

## License

Apache License 2.0 — see [LICENSE.txt](LICENSE.txt).
