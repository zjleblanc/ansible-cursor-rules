# ansible-cursor-rules

This repository is a **portable, non-hidden copy** of Ansible-oriented guidance that was originally authored as [Cursor](https://cursor.com) workspace rules (under `.cursor/rules/`). It is intended as **documentation and a structural example** for teams who want to capture the same ideas in wikis, internal handbooks, or other assistant contexts—not for drop-in use as Cursor configuration.

## Structure

| Path | Role |
|------|------|
| [`rules/ansible-zjleblanc-overview.mdc`](rules/ansible-zjleblanc-overview.mdc) | **Entry point:** prefer `zjleblanc.*` fully qualified collection names (FQCNs), when to reach for `ansible.builtin` / `community.*`, and an index to the collection-specific rule files. |
| [`rules/ansible-zjleblanc-*.mdc`](rules/) (six files) | **Deep references** for individual collections: modules, roles, filters, lookups, callbacks, and EDA sources, with parameters and return shapes summarized in tables. |

File names keep the `ansible-zjleblanc-*` prefix so they sort together and match cross-references inside the overview.

## Design

**Layered reference.** The overview sets global conventions (pin Galaxy collections, prefer matching `zjleblanc.*` content before unrelated modules). Each collection file drills into APIs, role variables, and edge cases so authors do not have to reverse-engineer behavior from scattered playbooks.

**Scope control (original Cursor behavior).** In Cursor, the overview attached to broad “Ansible workspace” paths; collection rules used tighter `globs` so only relevant files pulled in the heavy tables. Here, that metadata remains in YAML frontmatter as **documentation of intent**: which trees or naming patterns each file is meant to accompany. You can map those patterns to your own doc sets or lint rules.

**Single source of truth for parameters.** The rules favor tables aligned with `argument_spec`, role `defaults`, and real return keys—useful for reviews, onboarding, and consistency whether or not an editor loads them automatically.

## Frontmatter (YAML)

Each `.mdc` file may begin with a small YAML block. When these files lived under `.cursor/rules/`, Cursor interpreted the fields as follows:

- **`description`** — Short summary shown in rule pickers.
- **`globs`** — Path patterns limiting when a rule auto-attaches (collection rules); omitted on the overview where attachment used Cursor’s path logic described in the file body.
- **`alwaysApply`** — Whether the rule applies globally; here it is `false` so rules are contextual.

Readers treating this repo as plain documentation can ignore these keys or reuse `globs` as naming conventions for your own tooling.

## Using this repo

- **Human readers:** Start with the overview, then open the collection file that matches the Galaxy namespace you are using.
- **Other assistants or doc generators:** Ingest the Markdown bodies; strip or reinterpret frontmatter as needed.
- **Not intended:** Copying this tree into `.cursor/rules/` without review—paths and globs were tuned for a specific workspace layout; this copy is labeled as an **example** for Ansible development experience, not a guaranteed Cursor plug-in.

## License and provenance

Content reflects private collection APIs (`zjleblanc.*`). Keep usage aligned with your Galaxy or internal distribution policies.
