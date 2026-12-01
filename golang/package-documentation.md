# Package Documentation: Idioms and Intent

Temporary working note. Purpose: stop the yo-yo by separating *what Go tooling expects* from *what
different documentation forms are for*, then fixing a small, boring local convention.

## 1. The core framing

Go documentation is rendered from source comments by `go doc`, pkg.go.dev, and IDEs (gopls). The Go
blog's framing is still the best short statement: godoc comments are "just good comments, the sort
you would want to read even if godoc didn't exist," tightly coupled to the code they describe. A
package comment is therefore not a design log, changelog, or tutorial; it is the **front page of an
API contract** that happens to live in source.

Three questions keep intent stable:

1. **What is this package for, and what is it not for?** (orientation, boundaries)
2. **What must a caller know to use each exported thing correctly?** (contract)
3. **Where does a reader go next?** (pointers to examples, sibling packages, deeper docs)

If a paragraph does not answer one of those, it probably belongs elsewhere (see section 4).

## 2. Go idioms (authoritative expectations)

### 2.1 Package comments

From `go.dev/doc/comment` and the Go Code Review Comments wiki:

- Every package should have a package comment; it *introduces* the package and **sets expectations**
  for it. Especially in large packages, briefly overview the important API and link to details.
- The comment must be adjacent to the `package` clause with no blank line.
- Complete sentences; first sentence begins "Package <name> ..." because that sentence becomes the
  package synopsis in package lists. For `package main`, use "Command foo ...", "Binary foo ...",
  or "The foo command ...".
- Exactly one package comment per package. If several files have one, they are concatenated, which
  is rarely what anyone intended.
- Our default is stronger than the Go minimum: package documentation lives in `doc.go`, even for
  simple packages. That keeps the package comment out of ordinary source files, makes the
  one-comment rule easy to enforce, and gives the documentation a stable place to grow. A short
  package comment is still a short `doc.go`.
- Explicit boundaries are idiomatic: the `path` example says what it does *not* handle and points to
  `path/filepath`. This is the Go version of "scope, not sales pitch."
- File-scoped maintainer notes must never become godoc: place them after the import block, per
  Google's guide, not above `package` and not adjacent to a documented declaration. The local
  convention is in 4.2.

### 2.2 Types, functions, methods

- Types: say what each instance represents or provides. Document the zero value if it is useful
  but non-obvious; state concurrency guarantees that exceed the default; explain exported fields
  either in the type comment or per field.
- Defaults: an instance is assumed usable by one goroutine at a time; a top-level function is
  assumed safe to call from multiple goroutines. Document deviations, not the defaults. Google's
  best-practices notes that read-only operations are also assumed concurrency-safe.
- Funcs/methods: say what it returns, or what it does if called for side effects. "Reports whether"
  for bool results. Name multiple results in the signature when the comment needs to distinguish
  them. Call out special cases (`math.Sqrt`) and error behavior (`io.Copy` returns `err == nil`,
  not `err == EOF`).
- Do **not** explain the current algorithm or implementation in a doc comment; keep it in the
  function body. Asymptotic bounds are fine when callers need them (`sort.Sort`).
- Do not restate things the reader already knows: Google's guide says not to repeat implied
  `ctx` cancellation or obvious parameter meanings; document only error-prone or non-obvious
  fields and parameters, and document contexts whose behavior is unusual (e.g. returns `nil` on
  cancellation, or requires a value).
- Every exported name should have a doc comment. Dave Cheney's exception: don't write
  "// Read implements io.Reader" on a method; it says nothing useful.

### 2.3 Examples and rendering mechanics

- Runnable `Example*` functions in `_test.go` files appear in godoc and are the idiomatic way to
  show intended usage; Google's guide says they belong in tests, not production source. If a
  runnable example is infeasible, use an indented code block in a comment.
- Doc-comment syntax is a small subset of Markdown: paragraphs, `# Heading` (Go 1.19+), `[Name]`
  doc links and `[label]: URL` reference links, bullet/numbered lists, indented code blocks.
  `Deprecated:` paragraphs and `TODO(user):` / `BUG(user):` notes get special treatment.
- `gofmt` now canonicalizes doc-comment formatting; it does not rewrap prose, so semantic linefeeds (one sentence or
  phrase per line) make diffs readable and are explicitly endorsed by the Go docs.
- Unindented lists and braces are a classic rendering trap; indent code and list continuations, or
  let `gofmt` fix it. Verify with `go doc` / doc preview, not by eyeballing raw source.
- Package *name* is part of the documentation: short, lowercase, unique, named for what it
  provides rather than what it contains; avoid `util`, `common`, `api`, `types`. If two packages
  must always be imported together to be useful, they are probably one package.

### 2.4 What the Go experts emphasize

- Andrew Gerrand (godoc blog): comments start with a complete sentence naming the element; this
  makes generated docs readable and lets tools truncate to the first line sensibly.
- Dave Cheney (*Practical Go*): a comment should do one of three jobs — what (public symbols),
  how (inside the body), or why (external context). "Before you write the function, write the
  comment describing the function. If you find it hard to write the comment, then it's a sign that
  the code you're about to write is going to be hard to understand." Public API design deserves
  more scrutiny than implementation because it is expensive to change later; easy to use and hard
  to misuse (Josh Bloch).
- Google style guide: "Consider your likely audience in choosing what to document and at what
  depth. Maintainers, newcomers to the team, external users, and even yourself six months in the
  future may appreciate slightly different information." Write for the consumer of the API.

## 3. Broader design-expert advice

### 3.1 Diátaxis: choose the form before choosing the style

Diátaxis (Daniele Procida) identifies four needs; most documentation yo-yoing is really a failure to
decide which need a piece of text serves. Its "map" gives a compact decision table:

| Form         | Question answered         | Oriented to   | Form of text           |
|--------------|---------------------------|---------------|------------------------|
| Tutorial     | "Can you teach me to...?" | learning      | a lesson               |
| How-to guide | "How do I...?"            | goals         | a series of steps      |
| Reference    | "What is...?"             | information   | dry description        |
| Explanation  | "Why...?"                 | understanding | discursive explanation |

Its "compass" reduces the choice to two questions: **action or cognition?** and **acquisition or
application?** Content that informs action for skill acquisition is a tutorial; action for skill
application is a how-to; cognition for application is reference; cognition for acquisition is
explanation. Apply it at the level of a whole file *or a single paragraph*. Blurring the forms is
the source of most unmaintainable docs: a tutorial smuggled into a reference comment will rot, and
reference detail smuggled into a tutorial will bury the lesson.

Applied to Go:

- **Package comment** = mostly reference + orientation (a map of the API and its boundaries).
- **`doc.go` overview sections** ("Quick Start", "For New Users") = pointers into learning and
  explanation; keep them short and link out rather than becoming a full tutorial.
- **`Example*` tests** = the tutorial/how-to seed: working code a reader can copy.
- **`docs/*.md`** = tutorials, how-to guides, and deeper explanation; godoc links to them rather
  than duplicating them.

### 3.2 Quality attributes worth optimizing

- DORA's eight qualities (via Google's OpenDocs advisor): reliable, clear, findable, comprehensive,
  organized, up-to-date, accurate, relevant. They group into **structure** (organized, findable), **content**
  (comprehensive, relevant), **writing** (clear, accurate), and **maintenance**
  (up-to-date). "Reliable" is the product of getting the other seven right.
- Write the Docs principles: content should be skimmable, exemplary, consistent, current, and ARID ("accept (some)
  repetition in documentation" — docs must restate some logic, but keep it minimal);
  sources should be nearby the code and unique (no parallel maintenance of the same fact);
  publications should be discoverable, addressable, cumulative, and *complete for the concepts they
  choose to cover*. Notably: **incorrect documentation is worse than missing documentation**, so
  prefer a small accurate surface to a large speculative one.
- *Docs for Developers* (Bhatti et al.) distinguishes functional quality (does it achieve its
  purpose?) from structural quality (is it well written and organized?) and recommends editing in
  passes: **technical accuracy, completeness, structure, then clarity and brevity** — in that
  order. They also argue for writing quality criteria down explicitly instead of relying on taste.

### 3.3 Process advice that directly addresses "yo-yoing"

Diátaxis's workflow chapter says to use the framework as a **guide, not a plan**: don't build empty
tutorial/how-to/reference/explanation scaffolding; pick one small piece of existing documentation,
ask what user need it serves, make one immediate improvement, publish it, repeat. Structure should
emerge from consistently well-formed small pieces. Docs are never *finished*, but they can be *complete* at every stage.
That is a better answer to style churn than a one-time rewrite.

## 4. A stable local convention (proposal)

Decide by reader question, not by aesthetics. Fixed shape, minimal content, explicit destinations.

### 4.1 Package documentation in `doc.go`

Package documentation lives in `doc.go` by default, for every package including internal ones. The
file contains only the package comment and the package clause; no other file carries a package
comment. Keep it to roughly one screen, using `#` sections when there is more to say. Order is fixed:

1. `// Package <name> <what it provides>.` (one sentence, synopsis-quality).
2. One or two sentences of **why/boundary**: when to reach for it, what it deliberately does not do,
   and the sibling package to use instead when relevant.
3. A short **mental model**: the two to five key types or entry points, as `[Name]` doc links.
4. A pointer to a runnable `[Example...]` or `docs/...` file, when one exists.
5. Only non-default contracts: unusual concurrency/context/zero-value/error behavior.
6. A `Deprecated:` paragraph last, if deprecated, with the replacement.

Type and function comments follow section 2.2: name first, complete sentence, caller-facing facts
only. Implementation rationale goes in the body or an OpenSpec `design.md` — never in the doc
comment, because it cannot be kept honest there.

### 4.2 File maintainer comment

Every hand-written production Go file other than `doc.go` starts with a short maintainer comment
immediately after the import block. Test files follow the same rule when their purpose is not
obvious from the name; generated files are excluded.

```go
package views

import (
    // ...
)

// projection.go owns the projection builder and its registration lifecycle. Transport adapters
// belong in client.go; persistence belongs in store.go. This file must not import a concrete
// transport.

type Projection struct{}
```

Its job is to describe the **scope of this file** to someone deciding where code belongs. It is not
API documentation, not a change log, and not a place for design rationale. Keep it to one to three
lines: start with `<filename> <does what>`, and name at least one non-goal or boundary. Update it
when a file's responsibility moves. Because it sits after the imports and is separated from the
next declaration by a blank line, godoc does not include it.

### 4.3 Where content goes

`docs/` is reserved for **systematic** documentation: guiding users through durable workflows, or
thinking through a large component. Notes that only help us make a one-off change do not go there.

| Content                                | Home                                                      |
|----------------------------------------|-----------------------------------------------------------|
| Contract of an exported symbol         | doc comment on that symbol                                |
| Package orientation, scope, API map    | `doc.go` (see 4.1)                                        |
| Scope/responsibility of one file       | file maintainer comment after imports (see 4.2)           |
| Worked, compilable usage               | `Example*` in a `_test.go` file                           |
| Systematic rationale/trade-offs        | `docs/*.md` or OpenSpec design; linked from `doc.go`      |
| Systematic user task recipe            | `docs/*.md` how-to guide                                  |
| One-off contributor recipe             | `AGENTS.md`, script header, or a `run/` note; not `docs/` |
| Operator runbook                       | `docs/operations.md`                                      |

A **task recipe** is a how-to, not a tutorial: prerequisites, exact steps, expected result, and a
verification line. Recipes that would qualify here include connecting a client over HTTP/gRPC
(`docs/clients.md`), defining and running a projection (`docs/views-projections.md`), configuring
semantic search (`docs/semantic-search.md`), subscribing to changes
(`docs/subscription-watches.md`), running the cross-transport suite (`docs/system-tests.md`), and
operating/configuring the service (`docs/operations.md`, `docs/configuration.md`). A one-off
contributor action such as regenerating protobuf stubs or bumping a dependency belongs in
`AGENTS.md` or the script itself, not in `docs/`.

### 4.4 Review checklist

- Does the first sentence work as a standalone synopsis in a package list?
- Is there exactly one package comment, is it in `doc.go`, and does it state a boundary?
- Does every hand-written file (except `doc.go`) have a scope comment after the imports naming a
  non-goal or boundary?
- Is anything under `docs/` actually systematic (user guidance or key-component reasoning)?
- Do exported symbols start with their name and describe observable behavior, not implementation?
- Are defaults left unstated and only deviations documented (concurrency, context, zero value)?
- Is usage demonstrated by a runnable example rather than a prose essay?
- Are links/doc links used instead of duplicated text?
- Is every line within 120 characters (repo style in `AGENTS.md` and `docs/style-guide.md`)?
- Did `gofmt` and `go doc ./path` (or doc preview) render it the way intended?
- Editing order on changes: accuracy → completeness → structure → clarity/brevity.

Reject "style improvements" that merely move the same words between files; require a named reader
need and a destination. That is the rule that stops the oscillation.

## 5. Sources

- Go doc comments: https://go.dev/doc/comment
- Effective Go (commentary, names): https://go.dev/doc/effective_go
- Godoc: documenting Go code (Andrew Gerrand): https://go.dev/blog/godoc
- Go Code Review Comments (package comments): https://go.dev/wiki/CodeReviewComments
- Package names (Sameer Ajmani): https://go.dev/blog/package-names
- Google Go Style — decisions (commentary, package comments, examples): https://google.github.io/styleguide/go/decisions
- Google Go Style — best practices (documentation, audience, contexts, package size):
  https://google.github.io/styleguide/go/best-practices
- Practical Go (Dave Cheney): https://dave.cheney.net/practical-go/presentations/qcon-china.html
- Diátaxis: https://diataxis.fr/ ; map: https://diataxis.fr/map/
- Diátaxis compass: https://diataxis.fr/compass/ ; workflow: https://diataxis.fr/how-to-use-diataxis/
- Write the Docs, documentation principles: https://www.writethedocs.org/guide/writing/docs-principles/
- Google OpenDocs advisor, universal qualities: https://github.com/google/opendocs/blob/main/docs_advisor/part_2.md
- Docs for Developers (Bhatti et al.): https://docsfordevelopers.com/
