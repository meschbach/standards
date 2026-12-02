# Standards

Reusable, research-backed standards for building and reviewing software, written to be read by humans
and ingested by AI coding agents.

Status: growing library. Documents are maintained individually; each file states its own maturity.

## What this repository is

This is a **standards library**, not a product and not an application codebase. It accumulates
conventions, review criteria, and the evidence behind them, then keeps them in a form that can be
applied across many other repositories.

Each document answers three questions:

1. **What should we do?** A concrete convention, checklist, or template.
2. **Why should we do it?** The evidence and expert practice behind the convention.
3. **Where does it apply?** The scope, boundaries, and open questions.

## Who it is for

- **Humans** — engineers and reviewers who need a defensible, shared answer to "how do we write this?"
  and "why does this rule exist?"
- **AI agents and tools** — coding assistants that need to ingest a standard and apply it consistently
  during generation, review, and refactoring.

The same document serves both. Human-readable prose is intentional: if a rule cannot be explained
clearly to a person, an agent will not apply it reliably either.

## How to use this repository

### For humans

- Read a document in full before applying it; the evidence section is part of the standard, not
  preamble.
- Treat a document's status line as authoritative. "First stake" and "working note" mean the
  convention is provisional and open to revision.
- When you apply a standard in another repository, link back to the source document rather than
  copying it.

### For AI agents and tools

- Treat each document as **guidance for the repository you are working in**, not as instructions to
  modify this standards repository unless the task explicitly targets it.
- Prefer behavioral checklists over section-name checks. The goal is the reader outcome, not a
  specific heading.
- When a document says "proposal" or "open question," do not present it as settled policy.
- If you update a convention here, preserve the evidence, the scope, and the review checklist.

## What is here

| Document | Subject | Status |
|---|---|---|
| [`golang/package-documentation.md`](golang/package-documentation.md) | Go package documentation (`doc.go`, comments, examples, docs layout) | Working note |
| [`readme/first-stake.md`](readme/first-stake.md) | README conventions for applications, CLIs, and libraries | Provisional first stake |

More documents should follow the same pattern: one topic per file, grouped by language or domain
directory (`golang/`, `readme/`, `api/`, `git/`, ...).

## How documents are structured

New documents should follow a stable shape so both people and agents know where to look. The
existing documents already approximate it:

1. **Status and framing** — what this document is, and what it is not.
2. **Evidence** — research and practitioner practice behind the conventions.
3. **Convention** — the actual rules, templates, and defaults.
4. **Checklist** — behavioral questions that verify the outcome.
5. **Open questions** — what remains deliberately unsettled.
6. **Sources** — traceable citations, not just assertions.

This shape is a convention, not a straitjacket: longer documents may split sections, but should
not drop the distinction between evidence, rule, and checklist.

## Contributing a new standard

1. Start with a working note, not a final spec. Say what is provisional.
2. Cite primary sources for empirical claims. Separate "evidence shows" from "we choose."
3. Write behavioral checklists: questions that test whether a reader or user succeeded.
4. Name the boundary: where the standard does not apply, and what file it routes to instead.
5. Keep prose lines within 120 characters; tables and URLs are exempt.

## License

MIT. See [LICENSE](LICENSE).
